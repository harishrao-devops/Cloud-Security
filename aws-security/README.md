# AWS Security

## Overview

AWS Security focuses on protecting AWS accounts, identities, networks, workloads, applications, and data.

AWS follows the shared responsibility model.

AWS is responsible for security of the cloud.

Customers are responsible for security in the cloud.

## Security Areas

- IAM
- Network Security
- Secrets Management
- KMS and Encryption
- Storage Security
- Container Security
- Logging and Monitoring
- Compliance

## AWS Security Services

- AWS IAM
- IAM Identity Center
- AWS KMS
- AWS Secrets Manager
- Systems Manager Parameter Store
- AWS CloudTrail
- Amazon CloudWatch
- AWS Config
- Amazon GuardDuty
- AWS Security Hub
- AWS WAF
- AWS Network Firewall

## Security Principles

- Least privilege
- Strong authentication
- MFA
- Secure network design
- Encryption
- Secrets protection
- Continuous monitoring
- Defense in depth

## Security Architecture

```text
                    AWS Security
                         |
       +-----------------+-----------------+
       |                 |                 |
      IAM             Network             Data
       |                 |                 |
 Least Privilege     VPC Security      Encryption
 MFA                 Firewalls         KMS
 Roles               WAF               S3 Security
       |                 |                 |
       +-----------------+-----------------+
                         |
                    Monitoring
                         |
              +----------+----------+
              |                     |
          Detection             Compliance
              |                     |
          GuardDuty          CIS / PCI / ISO