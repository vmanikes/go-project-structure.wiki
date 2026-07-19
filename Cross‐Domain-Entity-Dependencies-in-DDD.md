# Cross-Domain Entity Dependencies in DDD

## Overview

When one domain entity depends on another domain in Domain-Driven Design, the fundamental principle is to **reference by ID, not by direct object reference**. This maintains proper aggregate boundaries and prevents tight coupling between domains.

## The Golden Rule: Reference by ID Across Aggregates

Each domain entity (when acting as an aggregate root) should be self-contained and responsible for its own invariants. When an entity in one domain needs to reference an entity in another domain, it should hold only the **identifier** (ID) of that entity, not the full object reference.

### Why Reference by ID?

- **Prevents crossing aggregate boundaries**: Saving multiple aggregate roots in a single transaction violates DDD principles and creates tight coupling
- **Minimizes persistence impact**: Creating or changing one aggregate has minimal impact on the system when you persist it, since you're not also modifying related aggregates
- **Enables independent evolution**: Each domain can evolve independently without breaking other domains
- **Supports distributed systems**: In microservices architectures, domains may be in separate databases or services entirely

## Implementation in Go

### Entity Structure with Cross-Domain References

Entities should store only IDs of entities from other domains:

```go
// internal/entity/order/entity.go
type Order struct {
    ID          OrderID
    CustomerID  CustomerID  // Reference by ID, not *Customer
    ProductIDs  []ProductID // Reference by ID, not []*Product
    TotalAmount Money
    Status      OrderStatus
}

// internal/entity/customer/entity.go
type Customer struct {
    ID    CustomerID
    Email Email
    Name  string
}

// internal/entity/product/entity.go
type Product struct {
    ID    ProductID
    Name  string
    Price Money
}
```

### Domain Services for Coordination

When business logic requires data from multiple domains, use a domain service that coordinates between them. The domain service injects multiple repository interfaces:

```go
// internal/services/order/interface.go
type OrderService interface {
    CreateOrder(customerID CustomerID, productIDs []ProductID) (*entity.Order, error)
}

// internal/services/order/order_impl.go
type orderService struct {
    orderRepo    datastore.OrderRepository
    customerRepo customer.CustomerRepository  // Importing other domain's interface
    productRepo  product.ProductRepository    // Importing other domain's interface
}

func (s *orderService) CreateOrder(customerID CustomerID, productIDs []ProductID) (*entity.Order, error) {
    // Fetch customer to validate it exists
    customer, err := s.customerRepo.GetByID(customerID)
    if err != nil {
        return nil, err
    }
    
    // Fetch products to calculate total
    products, err := s.productRepo.GetByIDs(productIDs)
    if err != nil {
        return nil, err
    }
    
    // Create order with just IDs
    order := &entity.Order{
        CustomerID: customer.ID,
        ProductIDs: extractIDs(products),
        TotalAmount: calculateTotal(products),
    }
    
    return s.orderRepo.Save(order)
}
```

**Critical**: When one domain imports another domain, it **MUST import the interface, not the concrete implementation**. This prevents circular dependencies.

## Managing Consistency Across Domains

### Option 1: Transactional Consistency (Use Sparingly)

Use this only when business invariants absolutely require it, and only within the same bounded context:

```go
func (s *orderService) CreateOrderWithInventory(customerID CustomerID, productID ProductID) error {
    // Begin transaction across both domains
    tx := s.db.Begin()
    defer tx.Rollback()
    
    // Reserve inventory
    if err := s.inventoryRepo.Reserve(tx, productID); err != nil {
        return err
    }
    
    // Create order
    if err := s.orderRepo.Create(tx, order); err != nil {
        return err
    }
    
    return tx.Commit()
}
```

### Option 2: Eventual Consistency with Domain Events (Preferred)

This is the recommended DDD approach for cross-domain coordination. When one domain changes, it publishes a domain event that other domains subscribe to:

```go
// internal/entity/order/entity.go
type Order struct {
    ID          OrderID
    CustomerID  CustomerID
    Status      OrderStatus
    events      []DomainEvent // Collect events
}

func (o *Order) Complete() {
    o.Status = OrderStatusCompleted
    o.events = append(o.events, OrderCompletedEvent{
        OrderID:    o.ID,
        CustomerID: o.CustomerID,
    })
}

// After saving the order, publish events
func (s *orderService) CompleteOrder(orderID OrderID) error {
    order, err := s.orderRepo.GetByID(orderID)
    if err != nil {
        return err
    }
    
    order.Complete()
    
    if err := s.orderRepo.Save(order); err != nil {
        return err
    }
    
    // Publish events asynchronously
    for _, event := range order.Events() {
        s.eventBus.Publish(event)
    }
    
    return nil
}
```

Other domain services listen and react to events:

```go
// internal/services/customer/customer_impl.go
func (s *customerService) HandleOrderCompleted(event OrderCompletedEvent) {
    customer, _ := s.customerRepo.GetByID(event.CustomerID)
    customer.IncrementOrderCount()
    s.customerRepo.Save(customer)
}
```

## Avoiding Circular Dependencies

Structure your packages to prevent circular dependencies by importing only interfaces from other domains:

```
internal/
├── entity/
│   ├── customer/entity.go
│   └── order/entity.go
└── services/
    ├── customer/
    │   ├── interface.go           # CustomerService interface
    │   └── customer_impl.go       # Implementation
    └── order/
        ├── interface.go           # OrderService interface
        └── order_impl.go          # Can import customer.CustomerRepository interface
```

The `order` service can import `customer.CustomerRepository` interface without creating circular dependency because it's importing the **interface**, not the implementation.

### The failure this prevents

This isn't a style preference — it's what keeps the compiler happy. If `order` imported the `customer` *implementation*, and `customer` ever reached back into `order` (say, to look up a customer's order history), you'd get two packages importing each other:

```
services/order    ──imports──▶ services/customer (impl)
services/customer ──imports──▶ services/order    (impl)
```

Go rejects this outright — there is no flag to disable it:

```
import cycle not allowed
package go-project-structure/src/internal/services/order
	imports go-project-structure/src/internal/services/customer
	imports go-project-structure/src/internal/services/order
```

Referencing by ID (so you never import the other domain's *entity*) and depending only on its *interface* (so the import graph stays one-directional) is exactly what makes the cycle impossible to form. If two domains genuinely need each other's data synchronously, that's a signal to rethink the boundary — or lift the coordination into a higher-level service or a domain event — rather than crossing implementations.

## When Entities Share Concepts Across Domains

If two domains need to share a concept (like "Customer" appearing in both Sales and Support contexts), DDD recommends modeling them separately in each bounded context:

- `SalesCustomer` in the sales domain (focuses on purchase history, lead score)
- `SupportCustomer` in the support domain (focuses on tickets, SLA)

These separate models can sync through **integration events** or a **shared kernel** pattern when necessary.

## Best Practices Summary

1. **Reference by ID**: Store only identifiers of entities from other domains, never full object references
2. **Domain Services Coordinate**: Use domain services to orchestrate operations that need data from multiple domains
3. **Import Interfaces Only**: When one domain depends on another, import only the interface to avoid circular dependencies
4. **Prefer Eventual Consistency**: Use domain events for cross-domain coordination rather than transactions spanning multiple aggregates
5. **Keep Aggregates Small**: Each aggregate should enforce its own invariants; cross-aggregate rules should use eventual consistency
6. **Separate Models Per Context**: When the same concept appears in multiple domains, model it separately in each bounded context

## Application to This Project Structure

In this Go project structure:

- Keep entities in `internal/entity/{domain}/` with only ID references to other domains
- Use domain services in `internal/services/{domain}/` to coordinate when business logic requires data from multiple domains
- Ensure domain implementations import only interfaces from other domains, never concrete implementations
- Consider implementing a messaging/event system in `internal/handlers/messaging/` for domain event publishing and subscription