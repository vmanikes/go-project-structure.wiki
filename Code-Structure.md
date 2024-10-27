# Structure

```
├── deployment
├── infra
├── src
│   ├── cmd
│   │   ├── command_1/main.go
│   │   ├── command_2/main.go
│   │   └── command_3/main.go
│   └── internal
│       ├── config/
│       ├── entity
│       │   ├── domain_1/
│       │   └── domain_2/
│       ├── handler
│       │   ├── http
│       │   │   └── domain_1
│       │   │       └── v1/
│       │   └── messaging
│       │       └── domain_2
│       │           └── v1/
│       ├── metrics/
│       ├── middleware
│       │   ├── http/
│       │   └── messaging/
│       ├── server
│       │   ├── http/
│       │   └── messaging/
│       └── services
│           ├── ai
│           │   ├── mocks
│           │   └── openai
│           ├── content_metrics_store
│           │   ├── mocks
│           │   └── s3
│           ├── platform
│           │   └── mocks
│           └── stats
│               ├── datastore
│               │   ├── dynamo
│               │   └── mocks
│               └── mocks
└── test_images
```