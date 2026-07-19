# Why I created this guide?

The most confusing question for new Go engineers when they start a service is "_How shall I organize the code?_", "_How can I structure the repo to make it extensible?_", etc. When I started writing Go back in 2017 I had the same questions, which was very overwhelming. I was so excited to write the code and surface my application in production but these questions inherently slowed me down a lot.

So I am writing this guide after building many battle-tested applications throughout my career. 

This structure helped build applications that are 
- Extensible
- Ready for changes
- Easier to test

What is this structure ideal for?
- Microservices and Monoliths

I hope this structure will help you in your Go journey :D

![Gophers Heart Balloon](https://github.com/user-attachments/assets/6db7bfe0-4c15-4f06-881b-ad7e58861a87)

## Where to start

New here? Read in this order:

1. **[Inspirations](Inspirations)** — the architecture ideas this structure is built on (start with the Hexagonal Architecture blog).
2. **[Code Structure](Code-Structure)** — the layout and the reasoning behind each package.
3. **[Example: The `orders` Domain, End to End](Example-Orders-Domain-End-to-End)** — the same rules as one concrete request traced through every layer.
4. **[Cross-Domain Entity Dependencies in DDD](Cross%E2%80%90Domain-Entity-Dependencies-in-DDD)** — how domains depend on each other without coupling.

