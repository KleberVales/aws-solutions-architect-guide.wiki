# Design scalable and loosely coupled architectures

This topic discusses how to design systems that are highly scalable and decoupled, ensuring that workloads can grow efficiently and resiliently without creating rigid dependencies between components.

## API creation and management (for example, Amazon API Gateway, REST API)

**What is API Creation and Management?**

**What is REST API?**

**Amazon API Gateway**

**What does API Gateway do?**

## AWS managed services with appropriate use cases (for example, AWS Transfer Family, Amazon SQS, AWS Secrets Manager)

**What are AWS Managed Services?**

**Example 1 — Amazon SQS**

**Example 2 — AWS Secrets Manager**

**Example 3 — AWS Transfer Family**

**Why AWS Recommends Managed Services**

**How does this help in decoupled architectures?**

## Caching strategies

**What is Cache?**

**Why use caching?**

**Common types of cache**

**Important cache patterns**

**TTL (Time To Live)**

**Examples of caching in AWS**

## Design principles for microservices (for example, stateless workloads compared with stateful workloads)

**What are Microservices?**

**Microservice Design Principles**

**Stateless vs. Stateful Workloads**

**How ​​to Solve Stateful Workload Problems**

**Example of a Modern Architecture**

**Why Stateless is Better for Scalability**

## Event-driven architectures

**What is Event-Driven Architecture?**

**Main Components**

**Example of Event-Driven Architecture**

**Benefits of Event-Driven Architecture**

**AWS Services Used in Event-Driven Architecture**

**Event-Driven with Serverless**

## Horizontal scaling and vertical scaling

The topic Horizontal scaling and vertical scaling deals with how to increase a system's capacity to handle more load (users, requests, or data).

There are two main ways to scale systems:

- Vertical scaling (scale up)
- Horizontal scaling (scale out)

**Vertical Scaling (Scale Up)**

**Horizontal Scaling (Scale Out)**

## How to appropriately use edge accelerators (for example, content delivery network [CDN])

The topic "How to appropriately use edge accelerators (for example, content delivery network – CDN)" discusses using globally distributed services to accelerate content delivery and reduce latency for users.

These services are called edge services because they operate in edge locations, which are closer to the users.

**What are Edge Accelerators?**

**What is a CDN?**

**Types of content accelerated by CDN**

**Benefits of using Edge Accelerators**

## How to migrate applications into containers

**What are Containers?**

**Why migrate applications to containers?**

**Steps to migrate an application to containers:**

**Container orchestration:**

**Typical container architecture:**

**Types of migration to containers:**

## Load balancing concepts (for example, Application Load Balancer [ALB])

**What is Load Balancing?**

**Application Load Balancer (ALB)**

**How ​​ALB Works**

**Types of Load Balancers on AWS**

**Intelligent Routing in ALB**

**Integration with Auto Scaling**

**Health Checks**

**Typical Architecture on AWS**

## Multi-tier architectures

**Presentation Tier (Frontend)**

**Application Tier (Backend / Lógica)**

**Data Tier (Database)**

## Queuing and messaging concepts (for example, publish/subscribe)

## Serverless technologies and patterns (for example, AWS Fargate, AWS Lambda)

## Storage types with associated characteristics (for example, object, file, block)

## The orchestration of containers (for example, Amazon ECS, Amazon EKS)

## When to use read replicas

## Workflow orchestration (for example, AWS Step Functions)

# Design highly available and/or fault-tolerant architectures



