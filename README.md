# 🔍 Splunk Lab 01: Enterprise & Universal Forwarder Setup on Windows 11

<div align="center">

![Splunk](https://img.shields.io/badge/Splunk-Enterprise-green?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows%2011-blue?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-success?style=flat-square)
![Lab](https://img.shields.io/badge/Lab-01-orange?style=flat-square)

</div>

---

## 📌 Overview

This lab demonstrates the deployment and configuration of a basic Splunk environment on a Windows 11 machine using **Splunk Enterprise** and **Splunk Universal Forwarder**.

The objective was to understand how log data is collected, forwarded, indexed, and searched within Splunk by building a fully functional end-to-end log ingestion pipeline.

---

## 🎯 Lab Objectives

* Install and configure Splunk Enterprise
* Install and configure Splunk Universal Forwarder
* Configure Splunk Enterprise as a receiving indexer
* Establish communication between Universal Forwarder and Splunk Enterprise
* Collect Windows Event Logs
* Verify log ingestion and indexing
* Perform basic security log analysis using SPL

---

## 🏗️ Lab Architecture

```
Windows 11 Host
│
├── Splunk Enterprise
│     ├── Search Head
│     └── Indexer
│
└── Universal Forwarder
      │
      ▼
   Port 9997
      │
      ▼
 Splunk Enterprise
```

### 📊 Data Flow

```
Windows Event Logs
        │
        ▼
Universal Forwarder
        │
        ▼
   Port 9997
        │
        ▼
 Splunk Enterprise
        │
        ▼
 Search & Reporting
```

---

## ⚙️ Environment Details

| Component           | Details            |
| ------------------- | ------------------ |
| Operating System    | Windows 11         |
| Splunk Enterprise   | Local Installation |
| Universal Forwarder | Local Installation |
| Receiving Port      | 9997               |
| Data Source         | Windows Event Logs |
| Search Interface    | Splunk Web         |

---

## 📥 Splunk Enterprise Installation

### ✓ Verification

Accessed Splunk Web:

```
http://localhost:8000
```

Successful login confirmed that Splunk Enterprise was operational.

![Splunk Enterprise Login](./01-splunk-login.png)
*Splunk Enterprise login page - Port 8000 accessible and running*

---

## 📤 Universal Forwarder Installation

During installation:

### ✓ Enabled Data Collection

* Application Logs
* Security Logs
* System Logs

### ✓ Service Account

```
Local System
```

### ✓ Deployment Server

```
Not Configured
```

---

## 🔗 Configuring Splunk Enterprise as Receiving Indexer

### Navigation Path

```
Settings
→ Forwarding and Receiving
→ Configure Receiving
→ New Receiving Port
```

### Configuration

```
Port: 9997
```

### ✓ Verification

```
Receiving Port Status: Enabled
```

![Receiving Port Configuration](./02-receiving-port-config.png)
*Port 9997 enabled and listening for forwarder connections*

---

## 🔌 Configuring Universal Forwarder

Navigate to the Universal Forwarder binary directory:

```powershell
cd "C:\Program Files\SplunkUniversalForwarder\bin"
```

> **Note:** If installed to a different location, adjust the path accordingly. Default paths are:
> - `C:\Program Files\SplunkUniversalForwarder\bin` (Standard installation)
> - `D:\SplunkUniversalForwarder\bin` (Custom installation example)

Add receiving indexer:

```powershell
.\splunk.exe add forward-server 127.0.0.1:9997
```

Verify connection:

```powershell
.\splunk.exe list forward-server
```

Output:

```
Active forwards:
127.0.0.1:9997
```

---

## 🧪 Validation & Testing

### Verify Monitored Inputs

```powershell
.\splunk.exe list monitor
```

---

### Verify Log Ingestion

Search:

```spl
index=*
| stats count by host sourcetype
```

### Results

| Host       | Sourcetype              |
| ---------- | ----------------------- |
| YOUR_HOST  | WinEventLog:Application |
| YOUR_HOST  | WinEventLog:Security    |
| YOUR_HOST  | WinEventLog:System      |

This confirmed that Windows Event Logs were successfully forwarded and indexed.

![Search Results - Data Ingestion](./03-search-results.png)
*SPL query results showing all three Windows Event Log sources indexed successfully*

---

## 🔍 Security Log Analysis

### Identify Most Common Security Events

```spl
index=* sourcetype="WinEventLog:Security"
| stats count by EventCode
| sort - count
```

### Sample Output

| EventCode | Count |
| --------- | ----- |
| 4798      | 6808  |
| 5379      | 4716  |
| 4799      | 343   |
| 4624      | 325   |
| 4672      | 309   |

---

## 📋 Important Windows Event IDs

| Event ID | Description                         |
| -------- | ----------------------------------- |
| 4624     | Successful Logon                    |
| 4625     | Failed Logon                        |
| 4634     | Logoff                              |
| 4648     | Explicit Credentials Used           |
| 4672     | Special Privileges Assigned         |
| 4798     | User Group Enumeration              |
| 5379     | Credential Manager Credentials Read |

---

## 🛠️ Troubleshooting Commands

### Check Splunk Services

```powershell
Get-Service *splunk*
```

### Verify Forwarding Status

```powershell
.\splunk.exe list forward-server
```

### Check Monitored Inputs

```powershell
.\splunk.exe list monitor
```

### Restart Universal Forwarder

```powershell
.\splunk.exe restart
```

### Check Splunk Enterprise Status

```powershell
.\splunk.exe status
```

---

## 📚 Key Concepts Learned

* Splunk Architecture
* Search Head
* Indexer
* Universal Forwarder
* Data Ingestion Pipeline
* Receiving Ports
* Windows Event Logging
* Basic SPL Queries
* Security Event Analysis
* Forwarder Configuration & Validation

---

## 🚀 Outcome

Successfully built a functional Splunk lab environment capable of collecting, forwarding, indexing, and searching Windows Event Logs using Splunk Enterprise and Universal Forwarder.

This lab established the foundation for future exercises involving:

* Custom Log Monitoring
* Multi-Host Data Collection
* Linux Log Ingestion
* Dashboards & Visualizations
* Alerts & Correlation Searches
* SOC Monitoring Use Cases

---

## 📂 Next Lab

➡️ **Lab 02 – Monitoring Custom Log Files Using Universal Forwarder**

Planned topics:

* Monitor custom log files
* Configure inputs.conf manually
* Forward application logs
* Create custom sourcetypes
* Search and analyze custom data

---
