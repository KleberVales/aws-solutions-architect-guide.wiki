# Design scalable and loosely coupled architectures

This topic discusses how to design systems that are highly scalable and decoupled, ensuring that workloads can grow efficiently and resiliently without creating rigid dependencies between components.

### API creation and management (for example, Amazon API Gateway, REST API)

This topic discusses how to design scalable and decoupled architectures using APIs as the central point of communication between services, applications, and users.

**📌 Concept**

- API (Application Programming Interface) → an interface that allows different systems or components to communicate.
- API Management → involves the creation, security, monitoring, and versioning of APIs.
- Amazon API Gateway → a managed AWS service for creating, publishing, maintaining, and securing REST, HTTP, and WebSocket APIs.

**🛠️ AWS Best Practices**

- API Creation
    - Use API Gateway to expose microservices or serverless functions (Lambda).
    - Support REST APIs and WebSocket APIs for synchronous and asynchronous communication.
- API Security
    - Authentication with IAM, Cognito, or Lambda Authorizers.
    - Apply throttling and rate limiting to prevent abuse.
    - Use a WAF (Web Application Firewall) to protect against SQL injection and XSS.
- Scalability and Decoupling
    - APIs allow services to be loosely coupled, communicating via well-defined calls.
    - Integration with SQS/SNS/EventBridge for event-driven architectures.
- Monitoring and Observability
    - Use CloudWatch for API metrics and logs.
    - Configure X-Ray for call tracking and performance analysis.
- Versioning and Lifecycle
    - Manage multiple API versions to support evolution without breaking existing clients.
    - Use stages in API Gateway (dev, test, prod).

### AWS managed services with appropriate use cases (for example, AWS Transfer Family, Amazon SQS, AWS Secrets Manager)

### Caching strategies

### Design principles for microservices (for example, stateless workloads compared with stateful workloads)

### Event-driven architectures

### Horizontal scaling and vertical scaling

### How to appropriately use edge accelerators (for example, content delivery network [CDN])

### How to migrate applications into containers

### Load balancing concepts (for example, Application Load Balancer [ALB])

### Multi-tier architectures

### Queuing and messaging concepts (for example, publish/subscribe)

### Serverless technologies and patterns (for example, AWS Fargate, AWS Lambda)

### Storage types with associated characteristics (for example, object, file, block)

### The orchestration of containers (for example, Amazon ECS, Amazon EKS)

### When to use read replicas

### Workflow orchestration (for example, AWS Step Functions)

# Design highly available and/or fault-tolerant architectures



