# 02 – Phishing Email Investigation

## SOC282 – Phishing Alert: Deceptive Mail Detected

**Platform:** LetsDefend  
**Event ID:** 257  
**Alert Category:** Phishing  
**Investigation Type:** Email Security Investigation  
**Classification:** True Positive (as reported by the lab investigation)

---

## 1. Alert Overview

A phishing alert was generated after a deceptive email containing a malicious attachment was detected.

The investigation focused on identifying malicious email indicators, reviewing the attachment reputation, and assessing the potential exposure of the recipient.

## 2. Investigation Methodology

### Step 1 – Initial Alert Triage

Reviewed the alert information, sender details, SMTP information, and the security action associated with the suspicious email.

### Step 2 – Attachment Analysis

Submitted the suspicious attachment for reputation analysis using VirusTotal.

**Finding:** The attachment was identified as malicious by the lab investigation.

### Step 3 – Email Security Investigation

Reviewed the email security evidence to understand whether the suspicious attachment had been delivered to the recipient.

**Finding:** The lab investigation indicated that the email was allowed and delivered.

### Step 4 – Endpoint Detection and Response

Reviewed the available EDR investigation evidence to assess the endpoint activity associated with the malicious attachment.

The lab playbook indicated that the attachment had been opened.

### Step 5 – Log Monitoring

Reviewed the available log monitoring information to support the investigation and correlate relevant activity.

### Step 6 – Incident Classification

The investigation was classified as a True Positive in the LetsDefend environment.

## 3. Indicators of Compromise

The following artifacts were identified as relevant during the lab investigation:

| Indicator | Description |
|---|---|
| Sender Address | Suspicious email sender |
| Attachment | Malicious email attachment |
| SHA-256 | Attachment hash referenced in the investigation |
| C2 Indicator | Indicator referenced in VirusTotal behavior details |

The exact sender address, attachment filename, hash, and C2 value should be added from the original lab evidence before publishing.

## 4. MITRE ATT&CK Mapping

| Technique | ID | Relevance |
|---|---|---|
| Phishing: Spearphishing Attachment | T1566.001 | Relevant technique to consider when a malicious attachment is delivered through phishing email. |

This is a potential mapping based on the scenario. The exact delivery method and targeting should be verified against the available evidence.

## 5. Investigation Findings

- A deceptive email triggered a phishing alert.
- The attachment was identified as malicious.
- The email was allowed and delivered according to the lab evidence.
- The investigation playbook indicated that the attachment had been opened.
- The alert was classified as a True Positive.

## 6. Recommended Security Actions

- Remove the malicious email from affected mailboxes.
- Block confirmed malicious sender addresses and indicators where appropriate.
- Review endpoint telemetry for suspicious processes or follow-on activity.
- Search for similar emails across the organization.
- Monitor for additional communication with identified malicious infrastructure.
- Reset credentials if evidence indicates credential compromise.

## 7. Conclusion

This investigation demonstrated the importance of combining email security analysis, file reputation checks, endpoint investigation, and log monitoring when handling phishing alerts.

The lab scenario highlighted the risk of malicious attachments being delivered and opened, emphasizing the importance of prompt containment and further endpoint investigation.

---

**Investigation Environment:** LetsDefend Simulated SOC  
**Author:** Pranay Parasa

**Original Write-up:** [Read on Medium](https://medium.com/@PranayXdefSec/eventid-257-soc282-phishing-alert-deceptive-mail-detected-69a71c35d658)
