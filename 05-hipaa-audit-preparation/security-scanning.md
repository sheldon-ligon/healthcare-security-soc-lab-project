
# Technical Security Scanning and Assessment

## Overview

Technical security assessments help identify vulnerabilities, insecure configurations, unauthorized services, and potential security threats within the proposed physician's office.

The following six security scans are proposed to evaluate the effectiveness of existing security safeguards and support HIPAA audit preparation.

## 1. Vulnerability Scanning

- **Tool:** Nessus
- **Target:** Servers, workstations, and supported network devices.
- **Purpose:** Identify known vulnerabilities, missing patches, outdated software, and insecure configurations.

### Assessment Objectives

- Identify known Common Vulnerabilities and Exposures (CVEs).
- Identify missing security updates.
- Evaluate vulnerability severity.
- Identify unsupported operating systems and applications.
- Prioritize vulnerabilities based on organizational risk.

## 2. Network and Port Scanning

- **Tool:** Nmap
- **Target:** Internal networks, server VLAN, and DMZ.
- **Purpose:** Identify active devices, accessible ports, and network services.

### Assessment Objectives

- Discover active network devices.
- Identify open ports and running services.
- Detect unauthorized network devices.
- Identify unnecessary network services.
- Validate network segmentation and firewall restrictions.

## 3. Malware Scanning

- **Tool:** Microsoft Defender Antivirus
- **Target:** Windows workstations and supported Windows servers.
- **Purpose:** Identify malicious software and potential endpoint compromises.

### Assessment Objectives

- Detect ransomware, trojans, and other malicious software.
- Identify potentially unwanted applications.
- Verify endpoint protection status.
- Review malware detection and quarantine records.
- Identify endpoints requiring further investigation.

## 4. Configuration Compliance Scanning

- **Tool:** OpenSCAP and platform-compatible assessment tools.
- **Target:** Supported operating systems and infrastructure components.
- **Purpose:** Evaluate system configurations against approved security baselines.

### Assessment Objectives

- Identify insecure system configurations.
- Detect configuration drift.
- Evaluate applicable security hardening requirements.
- Identify unnecessary services.
- Verify authentication and auditing configurations.

## 5. Database Security Assessment

- **Tool:** Oracle Database Security Assessment Tool (DBSAT).
- **Target:** Oracle Database 12c.
- **IP Address:** 10.10.30.30.
- **Network:** VLAN 30 – Server Network.
- **Purpose:** Identify database security weaknesses.

### Assessment Objectives

- Review database user accounts and privileges.
- Identify excessive permissions.
- Evaluate authentication configurations.
- Review database auditing configurations.
- Evaluate database encryption settings.
- Compare findings against proposed Week 4 hardening measures.

DBSAT version compatibility with Oracle Database 12c must be confirmed before conducting the assessment.

## 6. Web Application Security Scanning

- **Tool:** OWASP ZAP
- **Target:** Authorized web applications and patient portals, where applicable.
- **Purpose:** Identify application-level security vulnerabilities.

### Assessment Objectives

- Identify potential SQL injection vulnerabilities.
- Identify cross-site scripting (XSS) vulnerabilities.
- Evaluate HTTP security headers.
- Identify insecure application configurations.
- Identify potential sensitive information exposure.

## 7. Security Assessment Summary

| Assessment | Tool | Primary Security Objective |
|---|---|---|
| Vulnerability Scanning | Nessus | Identify known vulnerabilities |
| Network and Port Scanning | Nmap | Identify network exposure |
| Malware Scanning | Microsoft Defender | Detect malicious software |
| Configuration Compliance | OpenSCAP | Identify configuration weaknesses |
| Database Security | Oracle DBSAT | Evaluate database security |
| Web Application Security | OWASP ZAP | Identify application vulnerabilities |

## 8. Assessment Workflow

    Define Assessment Scope
             |
             v
    Obtain Authorization
             |
             v
    Conduct Security Scans
             |
             v
    Review and Validate Findings
             |
             v
    Assess Risk and Prioritize
             |
             v
    Document Findings
             |
             v
    Perform Remediation
             |
             v
    Rescan and Validate

## 9. Assessment Safety Requirements

- Obtain authorization before conducting security scans.
- Define approved targets and assessment scope.
- Schedule assessments to minimize disruption to patient care.
- Protect credentials used for authenticated scanning.
- Avoid disruptive testing against production healthcare systems.
- Secure scan reports containing sensitive information.
- Validate findings before initiating remediation.

## 10. SOC Integration

Relevant security assessment findings would support centralized security monitoring through SIEM-01.

| Component | Configuration |
|---|---|
| Monitoring System | SIEM-01 |
| IP Address | 10.10.50.10 |
| Network | VLAN 50 – Security Monitoring |

Vulnerability findings could be correlated with security events to support:

- Alert investigation.
- Asset risk identification.
- Threat detection.
- Incident prioritization.
- Remediation tracking.

Integration would depend on supported connectors, APIs, and log collection capabilities.

## Expected Security Benefits

- Improved visibility into technical security weaknesses.
- Reduced attack surface.
- Improved vulnerability management.
- Improved configuration compliance.
- Enhanced security monitoring and investigation capabilities.
- Support for HIPAA audit readiness.

## Implementation Status

This document represents a proposed technical security assessment plan.

The listed security scans have not been conducted against a live physician's office environment. No actual vulnerabilities, scan results, or remediation outcomes are claimed.

## References

- [NIST SP 800-115 – Technical Security Testing and Assessment](https://doi.org/10.6028/NIST.SP.800-115)
- [NIST SP 800-128 – Security-Focused Configuration Management](https://doi.org/10.6028/NIST.SP.800-128)
- [NIST SP 800-66 Rev. 2](https://doi.org/10.6028/NIST.SP.800-66r2)
- [Tenable Nessus](https://www.tenable.com/products/nessus)
- [Nmap](https://nmap.org/)
- [Microsoft Defender Antivirus](https://learn.microsoft.com/en-us/defender-endpoint/microsoft-defender-antivirus-windows)
- [OpenSCAP](https://www.open-scap.org/)
- [Oracle DBSAT](https://www.oracle.com/security/database-security/assessment-tool/)
- [OWASP ZAP](https://www.zaproxy.org/)

---

[Return to Week 5 Overview](README.md)
