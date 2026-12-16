
# NexaRetail — Enterprise Azure Cloud Architecture & Security

![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python)
![SQL](https://img.shields.io/badge/Azure_SQL-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Cloud_Security-00875A?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Implemented-success?style=for-the-badge)

## 1. Project Overview

NexaRetail is an enterprise-inspired e-commerce cloud infrastructure project designed and implemented on Microsoft Azure.

The project demonstrates practical cloud engineering, secure networking, high availability, application deployment, database integration, security operations, distributed transaction management and proactive infrastructure monitoring.

This project was implemented and validated in a live Microsoft Azure environment during December 2026.

## 2. Business Scenario

NexaRetail is a fictional online electronics retailer requiring a secure, reliable and scalable cloud environment.

The solution was designed to address the following business requirements:

- Maintain application availability during server failures.
- Protect internet-facing applications against web attacks.
- Restrict direct access to backend infrastructure.
- Secure database credentials and application secrets.
- Prevent duplicate orders during concurrent transactions.
- Detect security incidents and automate incident triage.
- Monitor infrastructure health and notify administrators.

## 3. Solution Architecture

![NexaRetail Azure Architecture](nexaretail-architecture.png)

*Figure 1. NexaRetail enterprise-inspired Azure cloud architecture integrating secure networking, high availability, private connectivity, SIEM/SOAR and infrastructure monitoring.*


```mermaid
flowchart TD
    U[Internet Users] -->|HTTPS 443| AGW
    U -->|HTTP 80 - Redirect| AGW

    subgraph Azure["Microsoft Azure Environment"]
        AGW["Application Gateway WAF v2"]

        subgraph WEB["Private Web Subnet - NSG Protected"]
            VM1["VM-Web-01: IIS and Flask"]
            VM2["VM-Web-02: IIS and Flask"]
        end

        AGW -->|HTTP 80 and 5000| VM1
        AGW -->|HTTP 80 and 5000| VM2

        VM1 --> PE1[SQL Private Endpoint]
        VM2 --> PE1

        VM1 --> PE2[Key Vault Private Endpoint]
        VM2 --> PE2

        PE1 --> SQL[Azure SQL Database]
        PE2 --> KV[Azure Key Vault]

        BAS[Azure Bastion] --> VM1
        BAS --> VM2

        VM1 --> NAT[NAT Gateway]
        VM2 --> NAT

        AGW --> LAW[Log Analytics Workspace]
        LAW --> SEN[Microsoft Sentinel]
        SEN --> SOAR[Automated Incident Triage]

        AGW --> MON[Azure Monitor]
        VM1 --> MON
        VM2 --> MON

        MON --> ACT[Action Group]
        ACT --> EMAIL[Email Notification]
    end
```

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | Microsoft Azure |
| Networking | VNet, Subnets, NSG |
| Compute | Windows Server 2022 |
| Load Balancing | Application Gateway WAF v2 |
| Web Server | Microsoft IIS |
| Backend | Python, Flask, Waitress |
| Frontend | HTML, CSS, JavaScript |
| Database | Azure SQL Database |
| Secret Management | Azure Key Vault |
| Identity | Managed Identity, Azure RBAC |
| Private Connectivity | Private Endpoints, Private DNS |
| Remote Administration | Azure Bastion |
| Outbound Connectivity | NAT Gateway |
| SIEM | Microsoft Sentinel |
| SOAR | Sentinel Automation Rules |
| Monitoring | Azure Monitor, Log Analytics |
| Query Language | KQL |
| Administration | Azure CLI, PowerShell |
| Encryption | HTTPS, TLS |

## 5. Network Architecture

The infrastructure uses a segmented virtual network with dedicated subnets for application delivery, backend services, private connectivity and administration.

| Subnet | Purpose |
|---|---|
| snet-appgw | Application Gateway |
| snet-web | Web and API servers |
| snet-api | Reserved for future API tier separation |
| snet-private-endpoints | SQL and Key Vault private connectivity |
| AzureBastionSubnet | Secure remote administration |

Both backend virtual machines operate without directly assigned public IP addresses.

Network Security Groups restrict inbound access to approved Application Gateway and Azure Bastion traffic.

## 6. Cloud Security Architecture

### Web Application Firewall

- Application Gateway WAF v2.
- Prevention mode enabled.
- Managed web application security rules.
- Custom User-Agent blocking.
- Rate-limiting protection.
- Firewall diagnostic logging.
- Controlled attack simulation and HTTP 403 verification.

### Identity and Secret Management

- System-assigned managed identities on both VMs.
- Azure RBAC authorization.
- Key Vault-based database credential retrieval.
- Restricted application database account.
- No database credentials embedded in application source code.

### Private Connectivity

- Azure SQL public network access disabled.
- Azure Key Vault public network access disabled.
- Approved private endpoint connections.
- Private DNS resolution.
- Restricted backend network access.

### TLS Security

- HTTPS listener on port 443.
- Self-signed TLS certificate for laboratory use.
- HTTP-to-HTTPS automatic redirection.
- HTTP 307 redirect verification.
- HTTPS website and API connectivity validated.

## 7. Application Architecture

NexaRetail includes a functional electronics storefront with:

- Dynamic product catalogue.
- Product search and filtering.
- Shopping cart.
- Live inventory information.
- REST API integration.
- Persistent order processing.
- Database transaction management.
- Duplicate-order prevention.

### REST API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/health | Application health |
| GET | /api/server | Processing server identification |
| GET | /api/products | Retrieve product catalogue |
| POST | /api/orders | Process and persist orders |

## 8. Database and Transaction Management

Azure SQL Database stores products, orders and order items.

Transaction management includes:

- Atomic order processing.
- Inventory validation.
- Conditional stock updates.
- Transaction rollback.
- Unique idempotency keys.
- Duplicate transaction detection.
- Consistent order responses across backend servers.

## 9. High Availability and Load Balancing

Two backend virtual machines operate behind Azure Application Gateway.

The solution uses:

- Backend pools.
- Health probes.
- Path-based routing.
- Automatic routing to healthy servers.
- Controlled server failure and recovery testing.

Application availability was maintained during the controlled failure of one backend VM.

## 10. Distributed Concurrency Testing

Five concurrent checkout requests were submitted using the same idempotency key.

| Test Metric | Result |
|---|---:|
| Concurrent requests | 5 |
| Successful responses | 5 |
| New orders created | 1 |
| Duplicate orders prevented | 4 |
| VM-01 processed requests | 3 |
| VM-02 processed requests | 2 |
| Inventory deduction | 1 unit |
| Consistent order ID | Verified |

The test demonstrated that duplicate requests processed by separate backend servers did not create duplicate database transactions.

## 11. Security Operations - SIEM and SOAR

Microsoft Sentinel was integrated with Application Gateway diagnostic logs through Log Analytics.

Implemented capabilities include:

- WAF security event collection.
- KQL-based security analytics.
- Rate-limit attack detection.
- Security incident generation.
- Incident investigation.
- Automated incident assignment.
- Automated incident tagging.
- Automated triage status updates.

## 12. Azure Monitor and Alerting

| Alert | Threshold | Severity |
|---|---|---|
| Unhealthy backend hosts | Greater than 0 | 1 |
| Failed requests | Greater than 10 in 5 minutes | 2 |
| VM-01 CPU utilization | Greater than 80% | 2 |
| VM-02 CPU utilization | Greater than 80% | 2 |

A controlled VM failure successfully triggered an Azure Monitor alert and delivered an email notification through an Action Group.

Infrastructure recovery was subsequently performed.

## 13. Final Validation Results

| Validation | Result |
|---|---|
| Virtual machines running | 2/2 |
| Healthy backend entries | 4/4 |
| Approved private endpoints | 2/2 |
| Enabled metric alerts | 4/4 |
| SQL public network access | Disabled |
| Key Vault public network access | Disabled |
| Managed identities | Enabled |
| WAF mode | Prevention |
| HTTPS connectivity | Passed |
| HTTP-to-HTTPS redirect | Passed |
| Concurrent transaction testing | Passed |
| Browser checkout | Passed |
| Infrastructure failure detection | Passed |
| Email alert delivery | Passed |

## 14. Technical Challenges and Solutions

| Challenge | Solution |
|---|---|
| Regional compute quota | Hosted IIS and Flask on shared backend VMs |
| Database regional availability | Deployed SQL Database in an available region |
| SQL connectivity | Private endpoints and Private DNS |
| Secure credential retrieval | Managed identities and Key Vault |
| Duplicate orders | Database-backed idempotency |
| Backend failure | Health probes and load balancing |
| HTTP redirection issue | Corrected listener routing configuration |
| Monitoring notification test failure | Validated using a real infrastructure alert |



## 15. Project Implementation Evidence

### 15.1 Azure Resource Group

Overview of the deployed NexaRetail cloud infrastructure.

![Azure Resource Group](Resource%20Group.png)

### 15.2 Virtual Network Architecture

Virtual network and subnet configuration supporting network segmentation and private connectivity.

![Virtual Network](vnet.png)

### 15.3 Application Gateway — Backend Health

Both backend virtual machines successfully passed the web and API health probes.

![Backend Health](01-backend-health.png)

### 15.4 NexaRetail E-Commerce Application

Functional storefront integrated with Flask REST APIs and Azure SQL Database.

![Product Catalogue](02-product-catalogue.png)

### 15.5 Successful Order Processing

End-to-end checkout demonstrating persistent database transactions, inventory updates and idempotent order processing.

![Order Confirmation](03-order-confirmation.png)

### 15.6 Private Endpoint Configuration

Private connectivity for Azure SQL Database and Azure Key Vault.

![Private Endpoints](Private-Endpints1.png)

### 15.7 Web Application Firewall

Application Gateway WAF configuration and web request inspection.

![WAF Policy](WAF-Policy1.png)

![WAF Policy Configuration](WAF-Policy2.png)

![WAF Body Inspection](05-waf-body-inspection.png)

### 15.8 Microsoft Sentinel — Security Operations

Security event monitoring, incident detection and investigation.

![Microsoft Sentinel](Sentinel.png)

### 15.9 Azure Monitor — Infrastructure Monitoring

Proactive infrastructure monitoring and operational alert configuration.

![Azure Monitor](Azure-Monitor.png)

![Unhealthy Host Count](04-unhealthy-host-metric.png)

### 15.10 Distributed Concurrency Testing

Five concurrent requests were processed across two backend servers using the same idempotency key.

| Validation Metric | Result |
|---|---:|
| Concurrent requests | 5 |
| Successful responses | 5 |
| Unique orders created | 1 |
| Duplicate orders prevented | 4 |
| VM-01 requests | 3 |
| VM-02 requests | 2 |
| Inventory reduction | 1 unit |
| Consistent order ID | Verified |

### 15.11 HTTPS and TLS Verification

| Test | Result |
|---|---|
| HTTP-to-HTTPS redirection | 307 Temporary Redirect |
| HTTPS website | 200 OK |
| HTTPS API health | Healthy |
| Local certificate validation | Passed |

### 15.12 Final Infrastructure Security Audit

| Security Control | Verified Result |
|---|---|
| Private backend virtual machines | 2/2 |
| Healthy backend entries | 4/4 |
| Private endpoint connections | 2/2 Approved |
| SQL public network access | Disabled |
| Key Vault public network access | Disabled |
| Key Vault RBAC | Enabled |
| Managed identities | System Assigned |
| WAF | Prevention Mode |
| Azure Monitor alerts | 4/4 Enabled |
| Operational email notification | Successfully received |



## 16. Skills Demonstrated

- Azure Cloud Engineering
- Cloud Security Engineering
- Virtual Network Architecture
- High Availability Design
- Application Gateway Administration
- Azure SQL Database Integration
- Identity and Access Management
- Security Incident Investigation
- SIEM and SOAR
- Infrastructure Monitoring
- REST API Development
- Distributed Transaction Management
- Cloud Troubleshooting
- Technical Documentation

## 17. Project Scope and Limitations

This project is an enterprise-inspired proof of concept rather than a production-certified e-commerce platform.

The implementation uses a self-signed frontend TLS certificate and private HTTP backend connections.

Customer authentication, real payment processing, cross-region disaster recovery, comprehensive performance testing and complete pending-checkout cancellation are outside the current implementation scope.

The CPU and failed-request alerts were configured but were not individually triggered during validation.

## 18. Source Code and Copyright

This public repository is intended for professional portfolio demonstration and technical review.

Complete application source code and deployment scripts are maintained separately and are not publicly distributed.

All rights reserved. No general permission for source code reuse, modification or commercial redistribution is granted.

## 19. Conclusion

NexaRetail demonstrates the practical design, deployment, security, monitoring and troubleshooting of a multi-service Microsoft Azure cloud environment.

The project integrates infrastructure engineering, application development, cloud security, security operations and operational resilience into a single functional cloud architecture.
