# Design secure access to AWS resources

### Access controls and management across multiple accounts

<p align="justify">This topic discusses how to design and manage secure access when an organization uses multiple AWS accounts. This is a common scenario in companies that adopt a multi-account strategy to separate workloads, environments (dev, test, prod), or business units.<p/>

**📌 Why use multiple accounts?**

- Workload isolation → each application or team has its own account.
- Enhanced security → failures in one account do not compromise others.
- Governance and compliance → facilitates the application of different policies per business unit.
- Cost control → each account has separate billing, but can be consolidated.

**🛠️ How to control access across multiple accounts**

- AWS Organizations
    - Creating a hierarchical account structure.
    - Applying Service Control Policies (SCPs) to limit permissions across all accounts.
- AWS Control Tower
    - Automation of multiple account creation and governance.
    - Application of security and compliance guardrails.
- IAM Roles and Cross-Account Access
    - Using AWS Security Token Service (STS) to allow users to assume roles in other accounts.
    - Role switching strategy for temporary and secure access.
- Federated Access (SSO)
    - Integration with corporate directories (Active Directory, SAML, OIDC).
    - Use of AWS IAM Identity Center (SSO) for centralized authentication across multiple accounts.
- Security Best Practices
    - Apply MFA to root and administrative users.
    - Follow the principle of least privilege in all policies.
    - Monitor access with CloudTrail and AWS Config.

### AWS federated access and identity services (for example, IAM, AWS IAM Identity Center)

<p align="justify">This topic discusses how to design secure and centralized access to AWS resources, especially in enterprise environments with multiple accounts and users.<p/>

**📌 Concept**

Federated Access: This means allowing users to authenticate using external credentials (e.g., Active Directory, Google Workspace, Okta) and receive permissions in AWS without needing to create individual IAM accounts.

Identity Services: These are the AWS mechanisms for managing identities, authentication, and authorization.

**🛠️ Main Services**

- AWS IAM (Identity and Access Management)
    - Creation of users, groups, and roles.
    - Definition of access policies (JSON).
    - Control of permissions based on the principle of least privilege.
- AWS IAM Identity Center (formerly AWS SSO)
    - Centralized authentication for multiple AWS accounts.
    - Integration with corporate directories (AD, SAML, OIDC).
    - Enables single sign-on (SSL) for AWS applications and accounts.
- AWS STS (Security Token Service)
    - Generation of temporary credentials for federated access.
    - Support for role switching and cross-account access.

**📌 Benefits of Federation**

- Centralization → users use their corporate credentials.
- Scalability → no need to create thousands of IAM users.
- Security → temporary credentials reduce the risk of data leaks.
- Governance → easy to apply consistent access policies across multiple accounts.

### AWS global infrastructure (for example, Availability Zones, AWS Regions)

This topic is essential for understanding how to design secure access to AWS resources, taking into account the overall cloud architecture.

**📌 Key Concepts**

- AWS Regions
    - Sets of data centers located in different parts of the world.
    - Each region is independent in terms of resources and services.
    - Region choice impacts latency, regulatory compliance, and cost.
- Availability Zones (AZs)
    - Subdivisions within a region, composed of physically separate data centers.
    - Each AZ has independent power, network, and connectivity.
    - Designing applications across multiple AZs increases resilience and high availability.

**🔐 Relationship with security and access**

- Isolation and segmentation
    - Use multiple accounts and multiple regions to separate sensitive workloads.
    - Ensure that regulated data remains in specific regions (e.g., LGPD requires data to be stored in Brazil).
- Resilience and redundancy
    - Replicating data across AZs for fault tolerance.
    - Using multi-region architectures for disaster recovery.
- Regional Access Control
    - Apply IAM and resource policies that restrict access to resources in specific regions.
    - Example: Allow users to access only S3 buckets in a specific region.
- Compliance and Governance
    - Choose regions that meet legal requirements (e.g., GDPR in Europe).
    - Use AWS Organizations + SCPs to enforce service usage restrictions in specific regions.

### AWS security best practices (for example, the principle of least privilege)

This topic covers best practices for designing secure access to AWS resources, ensuring that users and applications have only the permissions necessary to perform their functions—nothing more.

**📌 Main concepts**

- Principle of Least Privilege
    - Each user, application, or service should have only the strictly necessary permissions.
    - This prevents unauthorized access and reduces the impact in case of compromised credentials.
    - Example: an application that only needs to read objects in an S3 bucket should not have permission to delete or create objects.
- Protecting the root user
    - The AWS account root user should only be used for critical tasks (e.g., initial setup).
    - Always enable MFA (Multi-Factor Authentication).
    - Create IAM users for daily operations.
- Credential Management
    - Never embed access keys in code.
    - Use AWS Secrets Manager or SSM Parameter Store to store credentials.
    - Rotate keys and passwords regularly.
- Well-defined IAM policies
    - Use roles instead of users with persistent credentials.
    - Apply granular (JSON) policies that define specific actions and resources.
    - Avoid broad permissions such as "Action": "*" or "Resource": "*".
- Monitoring and Auditing
    - Enable AWS CloudTrail to log all API calls.
    - Use AWS Config to verify compliance with best practices.
    - Integrate with Amazon GuardDuty to detect suspicious access.

### The AWS shared responsibility model

This topic is crucial for understanding who is responsible for each aspect of security in the AWS cloud. It clearly defines the division of responsibilities between AWS (the cloud provider) and the customer (user/company).

**📌 Concept**

The Shared Responsibility Model establishes that:

- AWS is responsible for cloud security → physical infrastructure, hardware, network, data centers, basic services.
- The client is responsible for security in the cloud → access configuration, encryption, data management, user and application policies.

**🔐 AWS (Security of the Cloud) Responsibilities**

- Physical protection of data centers.
- Network and hardware infrastructure.
- Virtualization services and hypervisors.
- Availability and resilience of the global infrastructure.

**🔑 Client Responsibilities (Security in the Cloud)**

- Identity and Access Management (IAM) → users, roles, policies, MFA.
- Network configuration → security groups, NACLs, VPC design.
- Data protection → encryption at rest and in transit, backup and recovery.
- Governance and compliance → data retention, classification, regulatory compliance (LGPD, GDPR, HIPAA).
- Monitoring and auditing → CloudTrail, Config, GuardDuty.

# Design secure workloads and applications

### Application configuration and credentials security

This topic discusses how to design secure workloads and applications, ensuring that sensitive settings and credentials are protected against unauthorized access or leaks.

**📌 Concept**

- Application Configuration Security → protecting application configuration parameters (e.g., connection strings, endpoints, environment variables).
- Credentials Security → protecting credentials such as API keys, passwords, access tokens, and certificates.

**🛠️ AWS Best Practices**

- Credential Management
    - Never store access keys in code or repositories.
    - Use AWS Secrets Manager or SSM Parameter Store to store encrypted credentials.
    - Configure automatic password and key rotation.
- IAM Roles instead of static credentials
    - Applications running on EC2, Lambda, or ECS should use IAM Roles to obtain temporary permissions.
    - This avoids the use of static credentials and reduces the risk of data leaks.
- Encryption and protection of sensitive data
    - Use AWS KMS to encrypt secrets and settings.
    - Apply TLS/SSL to protect data in transit.
- Access segregation
    - Define who can read and who can manage credentials.
    - Apply the principle of least privilege in IAM policies.
- Monitoring and Auditing
    - Use CloudTrail to log access credentials and settings.
    - Integrate with GuardDuty to detect suspicious credential usage.

### AWS service endpoints

This topic discusses how applications and workloads securely and efficiently connect to AWS services, using endpoints to control traffic and reduce public exposure.

**📌 Concept**

An AWS service endpoint is the entry point to access an AWS service.

There are different types of endpoints that influence security, latency, and costs:

- Public Endpoints
    - Access via public internet.
    - Example: accessing Amazon S3 directly through the public endpoint.
    - Must be protected with TLS/SSL and restrictive access policies.
- VPC Endpoints
    - Permitem acesso privado a serviços AWS sem passar pela internet.
    - Dois tipos principais:
         - Gateway Endpoints → used for S3 and DynamoDB.
         - Interface Endpoints (PrivateLink) → used for other services (e.g., SNS, SQS, Secrets Manager).
     - They improve safety and reduce exposure.
- Regional vs. Global Endpoints
     - Some services have regional endpoints (e.g., S3 in us-east-1).
     - Others have global endpoints (e.g., IAM).
     - Choosing correctly ensures compliance and lower latency.

**🔐 Relationship with Security**

- Traffic control → using VPC Endpoints prevents data from traveling over the internet.
- Compliance → choosing regional endpoints ensures that data does not leave the region required by regulations (e.g., LGPD, GDPR).
- Resilience → regional endpoints allow failover between regions.
- Least privilege → applying IAM and resource policies to limit who can access endpoints.

### Control ports, protocols, and network traffic on AWS

This topic discusses how to design secure workloads and applications by controlling which ports, protocols, and traffic flows can be used within a VPC (Virtual Private Cloud) and between AWS resources.

**📌 Concept**

- Ports → identify specific services (e.g., 443 for HTTPS, 22 for SSH).
- Protocols → define how data is transmitted (e.g., TCP, UDP, ICMP).
- Network Traffic → data flow between instances, services, and external networks.

Controlling these elements is essential for security, performance, and compliance.

**🛠️ AWS Tools for Traffic Control**

- Security Groups
    - Instance-level virtual firewalls.
    - They control inbound and outbound traffic by port and protocol.
    - Example: allowing only HTTPS (443) traffic from specific IPs.
- Network ACLs (Access Control Lists)
    - Subnet-level firewalls.
    - Explicit allow/deny rules for traffic.
    - Useful for additional security layers.
- Route Tables
    - Define where traffic is routed within the VPC.
    - Control internet access via Internet Gateway or private networks via NAT Gateway.
- VPC Endpoints
    - Allow private access to AWS services without going through the internet.
    - Reduce exposure and increase security.
- Load Balancers (ALB, NLB)
    - Control inbound traffic to applications.
    - Can apply security rules and TLS to protect connections.

**🔐 Relationship with security**

- Minimize exposure → open only necessary ports (e.g., 443 for HTTPS).
- Traffic segregation → separate public and private subnets.
- Protection against attacks → block unused ports, apply WAF/Shield against DDoS.
- Compliance → ensure that sensitive traffic does not leave the required region.

### Secure application access

This topic discusses how to design workloads and applications that are accessed securely, ensuring that only authorized users and systems can interact with AWS resources.

**📌 Concept**

Secure Application Access means implementing mechanisms that:

- Control who can access the application.
- Define how access is granted (protocols, authentication, authorization).
- Ensure that access is secure, monitored, and compliant.

**🛠️ AWS Best Practices**

- Authentication and Authorization
    - Use AWS IAM Identity Center (SSO) for centralized authentication.
    - Implement AWS Cognito for end-user authentication (login, MFA, tokens).
    - Apply IAM Roles instead of hardcoded credentials for applications.
- Traffic Protection
    - Use TLS/SSL with AWS Certificate Manager (ACM) for secure connections.
    - Restrict ports and protocols with security groups and NACLs.
- Resource access control
    - Apply resource policies to services such as S3, KMS, and SNS.
    - Follow the principle of least privilege in IAM policies.
- Mitigating External Threats
    - Use AWS WAF to protect against SQL injection and XSS.
    - Use AWS Shield to mitigate DDoS attacks.
    - Monitor suspicious access with Amazon GuardDuty.
- Credential Management
    - Store secrets in AWS Secrets Manager or SSM Parameter Store.
    - Configure automatic credential rotation.


### Security services with appropriate use cases (for example, AWS Cognito, AWS GuardDuty, AWS Macie)

This topic discusses how to correctly choose and apply AWS security services to workloads and applications, ensuring protection against threats, compliance, and secure access.

**📌 Concept**

AWS offers several security services, each with specific use cases. The architect needs to know when and how to apply them to protect workloads.

**🛠️ Main Services and Use Cases**

- AWS Cognito
    - Function: Identity management and authentication of end users.
    - Use cases:
         - Secure login for web and mobile applications.
         - Support for MFA (Multi-Factor Authentication).
         - Integration with identity providers (Google, Facebook, AD).
- Amazon GuardDuty
    - Function: Machine learning-based threat detection.
    - Use cases:
         - Identify suspicious or malicious access attempts.
         - Detect misuse of credentials.
         - Monitor network traffic and logs for signs of attack.
- Amazon Macie
    - Function: Discovery and protection of sensitive data.
    - Use cases:
         - Identify Personally Identifiable Information (PII) in S3 buckets.
         - Classify and protect confidential data.
         - Meet compliance requirements (LGPD, GDPR, HIPAA).
- Other complementary services
    - AWS Shield → protection against DDoS attacks.
    - AWS WAF → protection against SQL injection and XSS.
    - AWS Secrets Manager → secure management of credentials and secrets.

### Threat vectors external to AWS (for example, DDoS, SQL injection)

This topic discusses how to design secure workloads and applications taking into account external threats that are not the direct responsibility of AWS, but rather of the customer.

**📌 Concept**

Threat vectors external to AWS are attacks and vulnerabilities that originate outside of the AWS infrastructure, typically exploiting misconfigurations, insecure code, or improper exposure of resources.

**🛠️ Key Examples**

- DDoS (Distributed Denial of Service)
    - Attacks that overwhelm applications with massive traffic.
    - Mitigation on AWS:
         - AWS Shield (DDoS protection).
         - Elastic Load Balancing (ELB) to distribute traffic.
         - Auto Scaling to absorb traffic spikes.
- SQL Injection
    - Attacks that exploit poorly validated input to manipulate databases.
    - Mitigation on AWS:
         - AWS WAF (Web Application Firewall) with rules to block SQL injection.
         - Best development practices (input sanitization, use of ORM).
- Cross-Site Scripting (XSS)
    - Insertion of malicious scripts into web pages.
    - Mitigation on AWS:
        - Rules in AWS WAF.
        - Validation and escaping of inputs in the application code.
- Credential Theft / Brute Force
    - Attempts to steal or brute-force credentials.
    - Mitigation on AWS:
        - AWS Cognito with MFA.
        - IAM Identity Center for centralized authentication.
        - Secrets Manager to protect credentials.

**🔐 Relationship with security**

- AWS Shared Responsibility Model → AWS protects the infrastructure, but the customer must protect applications against external vectors.
- Defense in Depth → Use multiple layers of protection (WAF, Shield, IAM, monitoring).
- Continuous monitoring → GuardDuty and CloudTrail to detect suspicious activity.

# Determine appropriate data security controls

### Data access and governance

**🔑 Data Access**

This refers to who can access the data, how, and under what conditions.\
In AWS, this involves:

- Identity and Access Control (IAM)
    - Define users, groups, and roles.
    - Apply access policies based on the principle of least privilege.
- Authentication and authorization
    - Use of MFA (Multi-Factor Authentication).
    - Integration with corporate directories (e.g., AWS SSO, Active Directory).
- Controlling access to specific data
    - Ex.: bucket policies in Amazon S3, permissions in RDS or DynamoDB.
    - Encryption in transit (TLS) and at rest (KMS, SSE).

**📜 Data Governance**

It is the set of processes, policies, and tools that ensure data is used correctly, securely, and in compliance with internal and external regulations.

- Data Classification
    - Identify sensitive data (PII, financial data, intellectual property).
    - Apply differentiated controls according to the level of sensitivity.
- Auditing and Monitoring
    - Using AWS CloudTrail to log access and changes.
    - AWS Config to verify policy compliance.
    - Amazon GuardDuty to detect suspicious access.
- Regulatory Compliance
    - Meeting standards such as LGPD, GDPR, HIPAA, and PCI-DSS.
    - Implementing policies for secure data retention and disposal.
- Data lifecycle management
    - Defining when and how data should be archived, migrated, or deleted.
    - Example: lifecycle policies in S3 for moving data to Glacier.


### Data recovery

**📌 What does Data Recovery mean?**

It is the ability to restore data and systems after events such as:

- Hardware or software failures
- Accidental data deletion
- File corruption
- Natural disasters or regional disruptions
- Malicious attacks (ransomware, DDoS, etc.)

**🛠️ Data Recovery Strategies on AWS**

- Automated Backups
    - Amazon RDS: Automatic backups and manual snapshots.
    - Amazon EBS: Volume snapshots for fast recovery.
    - Amazon DynamoDB: Continuous and on-demand backups.
- Data Replication
    - S3 Cross-Region Replication (CRR): Replicate objects between regions for high availability.
    - Aurora Global Database: Replication across multiple regions.
    - Amazon Redshift: Snapshots replicated in different regions.
- Disaster Recovery (DR) Strategies
    - Backup & Restore: Maintain backups and restore when necessary.
    - Pilot Light: Maintain a minimal version of the system ready for scaling.
    - Warm Standby: Maintain a reduced version of the environment running, ready to take over.
    - Multi-Site Active/Active: Active environments in multiple regions for immediate failover.
- Data lifecycle management
    - Lifecycle policies in S3 for archiving in Glacier.
    - Definition of secure data retention and disposal.

### Data retention and classification

**📌 What is Data Retention?**

Data Retention means defining how long data should be stored and in what format, considering:

- Legal and regulatory requirements (e.g., LGPD, GDPR, HIPAA, PCI-DSS).
- Business needs (e.g., maintaining logs for 1 year for auditing).
- Storage costs (using cheaper tiers like S3 Glacier for older data).

On AWS, this can be implemented with:

- S3 Lifecycle Policies → automatically move data to cheaper storage classes or delete it after a certain period.
- AWS Backup → define retention policies for RDS, EBS, and DynamoDB backups.
- Amazon Glacier / Glacier Deep Archive → long-term archiving.

**📌 What is Data Classification?**

Data classification is the process of categorizing data according to its sensitivity and importance.

Examples:

- Public data → can be accessed without restriction.
- Internal data → accessible only within the organization.
- Confidential/sensitive data → requires encryption, strict access control, and monitoring.

On AWS, this can be done with:

- Amazon Macie → identifies and classifies sensitive data (e.g., PII, financial information).
- IAM Policies → restricts access based on classification.
- AWS Config + CloudTrail → monitors compliance and access.


### Encryption and appropriate key management

**📌 What is Encryption?**

Encryption is the process of transforming data into a format that is unreadable to anyone who does not have the correct key.

In AWS, there are two main scenarios:

- Data at Rest
    - Encryption of EBS volumes, S3 buckets, RDS databases, DynamoDB tables.
    - Services such as AWS KMS (Key Management Service) and S3 Server-Side Encryption (SSE) are used to protect stored data.
- Data in Transit
    - Data protection while traveling across the network.
    - Use of TLS/SSL with AWS Certificate Manager (ACM) for web applications.
    - VPNs and secure connections (Direct Connect with MACsec).

**📌 What is Key Management?**

Key Management is the set of practices for creating, storing, controlling, and rotating encryption keys.

In AWS, this involves:

- AWS KMS (Key Management Service)
    - Creation and management of Customer Managed Keys (CMKs).
    - Access control to keys via IAM Policies.
    - Key usage auditing with CloudTrail.
- Key Rotation
    - Configure automatic KMS key rotation.
    - Renew SSL/TLS certificates in ACM to maintain connection security.
- Access segregation
    - Define who can use a key and who can administer the key.
    - Apply the principle of least privilege.





