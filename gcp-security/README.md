# GCP Security

## Overview

GCP Security focuses on protecting Google Cloud identities, organizations, projects, networks, workloads, applications, and data.

## Security Areas

- IAM
- Organization Policies
- Network Security
- Secrets Management
- KMS and Encryption
- Storage Security
- Container Security
- Logging and Monitoring
- Compliance

## GCP Security Services

- Cloud IAM
- Organization Policy
- Cloud KMS
- Secret Manager
- Cloud Audit Logs
- Cloud Monitoring
- Security Command Center
- VPC Firewall
- VPC Flow Logs
- Cloud Armor

## Security Principles

- Least privilege
- Strong identity management
- MFA
- Secure network design
- Encryption
- Secrets protection
- Centralized logging
- Continuous monitoring
- Defense in depth

## GCP Security Architecture

```text
                       GCP Security
                            |
        +-------------------+-------------------+
        |                   |                   |
       IAM             Organization          Network
        |                Policies               |
    Roles              Restrictions         Firewall
    Service            Governance           Cloud Armor
    Accounts                                VPC Security
        |                   |                   |
        +-------------------+-------------------+
                            |
                         Data
                            |
                    Encryption / KMS
                            |
                      Monitoring
                            |
                 Security Command Center