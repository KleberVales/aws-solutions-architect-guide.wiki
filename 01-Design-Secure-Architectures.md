# Design secure access to AWS resources

- Access controls and management across multiple accounts

- AWS federated access and identity services (for example, IAM, AWS IAM Identity Center)

- AWS global infrastructure (for example, Availability Zones, AWS Regions)

- AWS security best practices (for example, the principle of least privilege)

- The AWS shared responsibility model

# Design secure workloads and applications

- Application configuration and credentials security

- AWS service endpoints

- Control ports, protocols, and network traffic on AWS

- Secure application access

- Security services with appropriate use cases (for example, AWS Cognito, AWS GuardDuty, AWS Macie)

- Threat vectors external to AWS (for example, DDoS, SQL injection)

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

- Data recovery

- Data retention and classification

- Encryption and appropriate key management
