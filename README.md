# AWS-Cloud-Intrusion-Multi-Stage-Incident-Investigation

**Analyst:** Anthony Negron  
**Date:** May 2026  
**Tools:** AWS CloudTrail, Splunk SIEM, OSINT, CyberChef  
**Scope:** Cloud Misconfiguration, Credential Abuse, Cryptomining, and C2 Detection

---

## 📖 Table of Contents
* [Executive Summary](#-executive-summary)
* [Technical Environment](#-technical-environment)
* [Investigation Lifecycle](#-investigation-lifecycle)
* [MITRE ATT&CK Mapping](#-mitre-attck-mapping)
* [Indicators of Compromise](#-indicators-of-compromise)
* [Remediation](#-recommended-remediation)
* [Artifacts & Evidence](#-artifacts--evidence)

---

## 🛡️ Executive Summary
This repository documents a comprehensive investigation into a multi-stage enterprise intrusion. The incident originated from a **publicly leaked IAM access key** and escalated into **EC2 resource hijacking (cryptomining)** and **lateral movement** to internal user endpoints. 

As the lead investigator, I performed log correlation across AWS CloudTrail and endpoint telemetry to map attacker activity to the **MITRE ATT&CK Framework**, identified Indicators of Compromise (IoCs), and developed a remediation strategy to harden the environment.

---

## 🛠️ Technical Environment
* **Cloud Infrastructure:** AWS (IAM, EC2, CloudWatch)
* **SIEM/Analysis:** Splunk Enterprise (Log Correlation & Querying)
* **Visibility:** AWS CloudTrail, Sysmon (Endpoint), Network Traffic Logs
* **Attack Simulation:** Compromised `web_admin` credentials and `hoth` Linux server.

---

## 🕵️ Investigation Lifecycle

### 1. Initial Triage & Identification
The investigation was triggered by an AWS security notification regarding a leaked IAM access key belonging to the `web_admin` user, exposed via a public GitHub repository.

* **Alert ID:** `UR-AWS-20180820-0038`
* **Compromised Identity:** `web_admin`
* **Initial Discovery:** Identified unauthorized `DescribeInstances` and `RunInstances` calls originating from an unfamiliar IP address (`45.77.53.176`).

### 2. Cloud Escalation (Resource Hijacking)
The attacker utilized the leaked credentials to provision high-compute EC2 instances for cryptomining.

* **Evidence:** Correlation of `RunInstances` events with unusual CPU spikes monitored in CloudWatch.
* **IoC identified:** DNS queries to `coinhive.com` and associated mining pools (e.g., `ws005.coinhive.com`).

### 3. Lateral Movement & Endpoint Compromise
The attacker successfully moved from the cloud plane to the workload plane, compromising a Linux web server (`hoth`).

* **Technique:** Privilege Escalation via process creation logs.
* **Finding:** Identified a malicious file download (`colonelnew`) and subsequent `chmod +x` execution by the `tomcat8` user.
* **Decryption:** Found Base64 encoded strings in the process command line. Decoded via CyberChef to reveal a reverse shell pointing to the C2 server.

---

## 📊 MITRE ATT&CK Mapping

| Tactic | Technique | ID | Evidence |
| :--- | :--- | :--- | :--- |
| **Initial Access** | Valid Accounts: Publicly Leaked Credentials | [T1078.001](https://attack.mitre.org/techniques/T1078/001/) | IAM key leaked via GitHub. |
| **Execution** | Command and Scripting Interpreter: PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Malicious script execution on endpoints. |
| **Persistence** | Create Account: Local Account | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Unauthorized user creation on `hoth`. |
| **Impact** | Resource Hijacking | [T1496](https://attack.mitre.org/techniques/T1496/) | Unauthorized EC2 cryptomining. |

---

## 🚨 Indicators of Compromise (IoCs)
* **Attacker C2 IP:** `45.77.53.176`
* **Malicious Domain:** `coinhive.com`
* **File Hash (SHA256):** `99925199059EE049F7AEDA8904C2F5BDFBA86671FD7A5989BD60B72F26EF737C`
* **Suspicious URI:** `/admin/get.php`

---

## 📈 Recommended Remediation
1. **Immediate Identity Revocation:** Rotated all exposed AWS Access Keys and enforced MFA for the `web_admin` account.
2. **Resource Cleanup:** Terminated all unauthorized EC2 instances identified in the triage report.
3. **Secrets Management:** Implemented **AWS Secrets Manager** and integrated **GitHub Secret Scanning** to prevent future credential exposure.
4. **Detection Improvement:** Created a Splunk alert to trigger on `Anomalous CPU Usage + Mining DNS Correlation`.

---

## 📁 Artifacts & Evidence
* **[Triage Report](https://docs.google.com/document/d/1DiAKTSNzTu6WWkQ1aXYWv68vSDhNidvjR-dLrA6hCfY/edit?usp=sharing):** Full incident summary and timeline.
* **[Investigation Notes](https://docs.google.com/document/d/1UNgVd852u7Kp7m6miIptk-BhrApVTR91g4nYsje6WwI/edit?usp=sharing):** Deep dive into Splunk queries and raw log analysis.
* **[Log Evidence](https://docs.google.com/spreadsheets/d/1EROKuaaSqYv7OAQffdq_M5MJxSTKquBil5tip0dUBUA/edit?usp=sharing):** CSV export of suspicious process logs from endpoint `hoth`.
