# 💾 Azure Automated Backup & Recovery System

**Topics Covered:** Azure Backup, Recovery Services Vault, Azure File Share Backup, VM Backup, Azure Blob Storage, Azure Site Recovery, Azure Monitor, Log Analytics, Automation Accounts, Disaster Recovery

**Certification Alignment:**
- AZ-104: Microsoft Azure Administrator
- AZ-305: Designing Microsoft Azure Infrastructure Solutions
- AZ-500: Microsoft Azure Security Engineer
- SC-100: Microsoft Cybersecurity Architect

---

<p align="center">
  <img src="azureautomatedbackupsystem.png" alt="Azure Automated Backup System">
</p>

---

## 📖 Summary

This project focuses on building a centralized Azure Automated Backup & Recovery System that protects critical workloads from accidental deletion, ransomware, corruption, and infrastructure failures.

It demonstrates how to configure Azure Backup for Virtual Machines, Azure Files, SQL workloads, and Blob Storage, automate backup policies, monitor backup health, generate alerts, perform recovery testing, and implement disaster recovery using Azure Site Recovery.

---

## 🏢 Scenario

A company hosts its production applications in Azure using:

- Virtual Machines
- Azure File Shares
- SQL Databases
- Blob Storage
- Business-critical applications

Management requires:

- Automated daily backups
- Long-term retention
- Backup monitoring
- Disaster recovery capabilities
- Recovery testing
- Compliance reporting

The organization decides to implement an Azure Automated Backup & Recovery System.

---

## 🛠️ Steps

### 1️⃣ Create a Recovery Services Vault

Navigate to:

```text
Azure Portal
→ Recovery Services Vaults
→ Create
```

Configure:

| Setting | Value |
|----------|---------|
| Resource Group | RG-BACKUP |
| Vault Name | RSV-Production |
| Region | Australia East |

Enable:

- Backup Infrastructure
- Soft Delete
- Security Features

Verify vault deployment.

---

### 2️⃣ Configure Azure VM Backups

Navigate to:

```text
Recovery Services Vault
→ Backup
```

Select:

```text
Workload Type: Azure Virtual Machine
```

Protect VMs:

```text
WEB-SERVER01
APP-SERVER01
SQL-SERVER01
```

Create backup policy:

| Setting | Value |
|----------|---------|
| Frequency | Daily |
| Time | 11:00 PM |
| Retention | 30 Days |

Enable backup protection.

Validate first backup completion.

---

### 3️⃣ Protect Azure File Shares

Create Storage Account:

```text
stbackupprod01
```

Create File Share:

```text
companyfiles
```

Navigate to:

```text
Recovery Services Vault
→ Backup
→ Azure File Shares
```

Configure:

```text
Backup Frequency: Daily
Retention: 90 Days
```

Verify backup snapshots are created successfully.

---

### 4️⃣ Configure SQL Backup Protection

Protect SQL databases running inside Azure VMs.

Navigate to:

```text
Recovery Services Vault
→ Backup
→ SQL in Azure VM
```

Enable protection for:

```text
SalesDB
HRDB
InventoryDB
```

Configure:

```text
Full Backup: Weekly
Differential Backup: Daily
Transaction Log Backup: Every 15 Minutes
```

Validate backup jobs.

---

### 5️⃣ Enable Blob Storage Protection

Create Storage Account:

```text
stcriticaldata01
```

Enable:

```text
Blob Versioning
Soft Delete
Point-In-Time Restore
Change Feed
```

Configure retention:

```text
30 Days
```

Upload test files and validate recovery operations.

---

### 6️⃣ Configure Backup Monitoring

Navigate to:

```text
Azure Monitor
→ Alerts
```

Create alerts for:

| Alert Type | Trigger |
|------------|----------|
| Backup Failure | Any Failed Backup |
| Recovery Failure | Restore Job Failed |
| Vault Storage Threshold | 80% Capacity |
| Protected Resource Status | Unhealthy |

Connect alerts to:

```text
Action Groups
Email Notifications
Teams Notifications
```

Verify alert delivery.

---

### 7️⃣ Create Log Analytics Workspace

Navigate to:

```text
Azure Monitor
→ Log Analytics Workspace
→ Create
```

Connect:

```text
Recovery Services Vault
Azure Backup Reports
```

Run KQL queries:

```kusto
AddonAzureBackupJobs
| summarize Count=count() by JobStatus
```

Analyze:

- Backup Success Rate
- Failed Jobs
- Protected Workloads
- Storage Consumption

---

### 8️⃣ Automate Backup Reporting

Create:

```text
Automation Account
```

Configure Runbooks:

#### Daily Backup Report

```text
Collect Backup Status
Generate Report
Email Administrators
```

#### Weekly Recovery Validation

```text
Verify Backup Jobs
Check Retention Policies
Validate Recovery Points
```

Schedule automated execution.

---

### 9️⃣ Configure Disaster Recovery

Navigate to:

```text
Azure Site Recovery
```

Protect critical VMs:

```text
WEB-SERVER01
APP-SERVER01
SQL-SERVER01
```

Configure replication:

```text
Primary Region: Australia East
Secondary Region: Australia Southeast
```

Enable:

- Continuous Replication
- Failover Testing
- Recovery Plans

Validate disaster recovery readiness.

---

### 🔟 Perform Recovery Testing

Simulate:

```text
Accidental File Deletion
VM Failure
Database Corruption
Regional Outage
```

Perform restores:

#### File Recovery

```text
Azure File Share Snapshot Restore
```

#### VM Recovery

```text
Restore VM from Recovery Point
```

#### Database Recovery

```text
Point-in-Time Restore
```

Document Recovery Time Objectives (RTO) and Recovery Point Objectives (RPO).

---

### 1️⃣1️⃣ Create Backup Operations Dashboard

Build a centralized dashboard displaying:

#### KPIs

```text
Protected Resources
Backup Success Rate
Failed Jobs
Recovery Points
Vault Storage Usage
```

#### Visualizations

```text
Backup Status Trend
Protected Workloads
Storage Consumption
Recovery Success Rate
Backup Job History
```

Validate dashboard accuracy.

---

## 🎯 Learning Outcomes

By completing this project, you will be able to:

- Configure Azure Backup
- Protect Azure Virtual Machines
- Protect Azure File Shares
- Configure SQL workload backups
- Implement Blob Storage protection
- Monitor backup health
- Automate backup reporting
- Perform recovery testing
- Implement disaster recovery solutions
- Design enterprise backup strategies

---

## ✅ Services Used

- Recovery Services Vault
- Azure Backup
- Azure Virtual Machines
- Azure File Shares
- Azure Storage Account
- Azure Blob Storage
- Azure Site Recovery
- Azure Monitor
- Log Analytics Workspace
- Automation Account
- Action Groups
- Azure Policy

---
