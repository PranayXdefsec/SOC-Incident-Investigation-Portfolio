# 🛡️ SOC Alert Investigation & Incident Triage Portfolio

![SOC](https://img.shields.io/badge/Domain-Security%20Operations-blue)
![Blue Team](https://img.shields.io/badge/Focus-Blue%20Team-darkblue)
![Platform](https://img.shields.io/badge/Lab-LetsDefend-green)
![Status](https://img.shields.io/badge/Status-Active-success)

## 👨‍💻 About This Project

This repository documents my hands-on Security Operations Center (SOC) alert investigation exercises performed using the LetsDefend simulated SOC environment.

The purpose of this portfolio is to demonstrate my understanding of security alert triage, malware investigation, phishing detection, Cyber Threat Intelligence (CTI), Indicator of Compromise (IOC) identification, and incident response fundamentals.

Each investigation is documented with its alert details, investigation methodology, supporting evidence, findings, and analyst recommendations.

## 🎯 Investigation Objectives

- Understand SOC alert triage and investigation workflows.
- Identify malicious files, suspicious emails, and potentially malicious URLs.
- Analyze Indicators of Compromise (IOCs).
- Review available EDR and log monitoring evidence.
- Understand incident classification and response procedures.
- Document findings using a structured SOC investigation format.

## 🔍 Investigation Cases

| No. | Investigation | Alert ID | Category |
|---|---|---|---|
| 01 | Malicious File/Script Download Attempt | SOC137 / 76 | Malware |
| 02 | Phishing Alert – Deceptive Mail Detected | SOC282 / 257 | Phishing |
| 03 | Requested Threat Intelligence URL Address | SOC105 / 75 | Threat Intelligence |

### 01. Malware Investigation
**SOC137 – Malicious File/Script Download Attempt**

Investigated a suspicious document download alert, reviewed file reputation using VirusTotal, examined EDR evidence, and assessed the device's security action.

[View Investigation](./01-Malware-Investigation/README.md)

### 02. Phishing Email Investigation
**SOC282 – Phishing Alert: Deceptive Mail Detected**

Investigated a phishing alert involving a malicious email attachment, examined file and sender indicators, and reviewed the available email security, EDR, and log monitoring evidence.

[View Investigation](./02-Phishing-Investigation/README.md)

### 03. Cyber Threat Intelligence Investigation
**SOC105 – Requested T.I. URL Address**

Investigated a high-severity threat intelligence alert involving a suspicious shortened URL, reviewed network indicators, and assessed the device action and containment requirements.

[View Investigation](./03-Threat-Intelligence-Investigation/README.md)

## 🧰 Tools & Technologies

- LetsDefend – Simulated SOC environment
- VirusTotal – File reputation analysis
- EDR – Endpoint investigation
- Log Monitoring – Event and activity review
- MITRE ATT&CK – Adversary technique reference

## 🧠 Skills Demonstrated

- SOC Alert Triage
- Malware Investigation Fundamentals
- Phishing Email Analysis
- Cyber Threat Intelligence
- IOC Identification
- File Hash Analysis
- EDR Investigation
- Log Analysis Fundamentals
- Incident Classification
- Incident Response Fundamentals
- Technical Investigation Documentation

## 📚 Investigation Write-ups

Detailed investigation walkthroughs are also available on Medium:

1. [SOC137 – Malicious File/Script Download Attempt](https://medium.com/@PranayXdefSec/soc137-malicious-file-script-download-attempt-76-letsdefend-io-02c39f5b5d98)
2. [SOC282 – Phishing Alert](https://medium.com/@PranayXdefSec/eventid-257-soc282-phishing-alert-deceptive-mail-detected-69a71c35d658)
3. [SOC105 – Requested T.I. URL Address](https://medium.com/@PranayXdefSec/75-soc105-requested-t-i-url-address-cti-challenge-5b889f85232c)

## ⚠️ Disclaimer

All investigations documented in this repository were performed in the LetsDefend simulated SOC environment for educational and learning purposes.

These exercises do not represent actual enterprise security incidents or professional incident response engagements. Findings and conclusions are limited to the evidence available in the respective lab scenarios.

---

**Author:** Pranay Parasa  
**Focus:** SOC Analyst | Blue Team | Cyber Threat Intelligence
