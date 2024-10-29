# Structure Tree

```
├── README.md
├── go.mod
└── src
    ├── cmd
    │   ├── command_1
    │   │   └── main.go
    │   └── command_2
    │       └── main.go
    └── internal
        ├── config
        │   └── config.go
        ├── entity
        │   ├── domain_1
        │   │   └── entity.go
        │   └── domain_2
        │       └── entity.go
        ├── handlers
        │   ├── grpc
        │   │   └── v1
        │   │       ├── handlers.go
        │   │       └── models.go
        │   ├── http
        │   │   └── v1
        │   │       ├── handlers.go
        │   │       └── models.go
        │   └── messaging
        │       └── v1
        │           ├── handlers.go
        │           └── models.go
        ├── metrics
        │   └── metrics.go
        ├── middlewares
        │   ├── grpc
        │   │   └── middleware.go
        │   ├── http
        │   │   └── middleware.go
        │   └── messaging
        │       └── middleware.go
        ├── server
        │   ├── grpc
        │   │   └── server.go
        │   ├── http
        │   │   └── server.go
        │   └── messaging
        │       └── server.go
        └── services
            ├── domain_1
            │   ├── datastore
            │   │   ├── interface.go
            │   │   ├── mongo
            │   │   │   ├── mongo.go
            │   │   │   └── types.go
            │   │   └── mysql
            │   │       ├── mysql.go
            │   │       └── types.go
            │   ├── domain_1_impl.go
            │   └── interface.go
            └── domain_2_thirdparty
                ├── domain_2_impl_1
                │   └── impl_1.go
                ├── domain_2_impl_2
                │   └── impl_2.go
                └── interface.go
```

# Structure Explanation