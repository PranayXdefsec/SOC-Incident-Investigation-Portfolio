# 03 – Cyber Threat Intelligence Investigation

## SOC105 – Requested Threat Intelligence URL Address

**Platform:** LetsDefend  
**Event ID:** 75  
**Alert Category:** Threat Intelligence  
**Severity:** High  
**Investigation Type:** Suspicious URL and Network Indicator Analysis  
**Final Classification:** Refer to the original lab verdict before assigning a final classification.

---

## 1. Alert Overview

A high-severity security alert was generated after an endpoint attempted to access a URL identified by the threat intelligence detection rule.

The investigation focused on reviewing the suspicious URL, source endpoint, destination network indicator, and device action.

## 2. Alert Details

| Attribute | Value |
|---|---|
| Event ID | 75 |
| Rule Name | SOC105 – Requested T.I. URL Address |
| Source IP | 10.15.15.12 |
| Source Hostname | MarksPhone |
| Destination IP | 67.199.248.10 |
| Destination Hostname | bit.ly |
| Requested URL | https://bit.ly/TAPSCAN |
| Device Action | Allowed |
| Severity | High |

## 3. Investigation Methodology

### Step 1 – Initial Alert Triage

Reviewed the alert severity and detection rule to understand why the activity triggered a threat intelligence alert.

### Step 2 – URL Investigation

Examined the requested shortened URL:

`https://bit.ly/TAPSCAN`

Shortened URLs can conceal their final destinations. Therefore, their destination and reputation should be verified using safe threat intelligence analysis methods.

### Step 3 – Network Indicator Analysis

Reviewed the source and destination network information.

**Source:** 10.15.15.12  
**Destination:** 67.199.248.10

The endpoint was identified as MarksPhone.

### Step 4 – Device Action Review

Reviewed the security device action associated with the connection.

**Finding:** The device action was recorded as Allowed.

This indicates that the connection was not blocked by the device according to the lab alert.

### Step 5 – Containment Considerations

The investigation highlighted the importance of reviewing the affected endpoint and considering user containment based on the available evidence and the lab response workflow.

## 4. Indicators of Compromise

| Indicator | Value |
|---|---|
| Source IP | 10.15.15.12 |
| Source Hostname | MarksPhone |
| Destination IP | 67.199.248.10 |
| Destination Hostname | bit.ly |
| Requested URL | https://bit.ly/TAPSCAN |

**Important:** These indicators are reproduced from the lab scenario. The shortened URL's final destination and current malicious reputation have not been independently verified in this report.

## 5. MITRE ATT&CK Mapping

No specific ATT&CK technique is assigned without sufficient evidence of the underlying activity.

Potential techniques should be mapped only after reviewing the URL destination, subsequent endpoint activity, and confirmed attack behavior.

## 6. Investigation Findings

- A high-severity threat intelligence alert was triggered.
- The affected endpoint was MarksPhone.
- The endpoint requested a suspicious shortened URL.
- The device action was recorded as Allowed.
- Further investigation and containment assessment were required.

## 7. Recommended Security Actions

- Investigate the final destination of the shortened URL using safe analysis methods.
- Review DNS, proxy, firewall, and endpoint logs.
- Determine whether any malicious content was downloaded or executed.
- Block confirmed malicious destinations through appropriate security controls.
- Assess the affected endpoint for signs of compromise.
- Apply user or endpoint containment if supporting evidence justifies it.

## 8. Conclusion

This investigation demonstrated the importance of threat intelligence monitoring, suspicious URL analysis, network indicator examination, and security device action review.

The Allowed device action highlighted a potential security exposure requiring further investigation.

---

**Investigation Environment:** LetsDefend Simulated SOC  
**Author:** Pranay Parasa

**Original Write-up:** [Read on Medium](https://medium.com/@PranayXdefSec/75-soc105-requested-t-i-url-address-cti-challenge-5b889f85232c)
