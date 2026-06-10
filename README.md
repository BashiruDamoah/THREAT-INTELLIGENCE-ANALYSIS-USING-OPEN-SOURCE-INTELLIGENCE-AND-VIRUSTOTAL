# THREAT-INTELLIGENCE-ANALYSIS-USING-OPEN-SOURCE-INTELLIGENCE-AND-VIRUSTOTAL
Practical cyber threat intelligence investigation of a suspicious domain using OSINT techniques and VirusTotal.
# Practical Threat Intelligence Analysis of Suspicious Cyber Infrastructure Using OSINT and VirusTotal

A structured cyber threat intelligence investigation conducted using Open-Source Intelligence (OSINT) techniques to analyze a suspicious domain suspected of being associated with phishing or malware-related cyber infrastructure.

---

## Overview

This project presents a practical threat intelligence investigation performed entirely using passive OSINT methods. The goal was to determine whether a suspicious domain formed part of malicious cyber infrastructure, identify related subdomains and IP addresses, and evaluate the potential threat level posed to organizations.

All analysis was conducted without active intrusion, unauthorized scanning, or exploitation of any kind.

---

## Tools Used

- **VirusTotal** — Primary intelligence platform for domain reputation, DNS records, SSL certificates, subdomain enumeration, and relationship graph analysis
- **WHOIS Lookup** — Domain registration and ownership data
- **VirusTotal Graph** — Infrastructure relationship visualization

---

## Investigation Methodology

The investigation followed a structured step-by-step workflow:

### Step 1 — Identify the Seed Indicator
A suspicious domain (`mzansipay.com`) was identified as the starting point of the investigation. This domain was suspected of being linked to phishing or malware distribution activity targeting financial organizations.

### Step 2 — Domain Reputation Analysis
The domain was submitted to VirusTotal for reputation analysis. Results showed that **11 out of 93 security vendors** flagged the domain as malicious or associated with phishing activity. Vendors including Sophos, SOCRadar, Seclookup, Phishing Database, and Lionic all returned positive detections for phishing or malware.

### Step 3 — DNS and Hosting Infrastructure Analysis
DNS records were retrieved from VirusTotal to determine:
- The IP address the domain resolves to (`41.185.8.219`)
- Mail exchange (MX) servers linked to the domain
- Name servers (NS) pointing to `linus.ns.1.gnd.co.za` and related hosts
- SOA records confirming hosting configuration

This revealed that the domain was hosted on centralized infrastructure, a pattern commonly seen in coordinated phishing operations.

### Step 4 — WHOIS Lookup
A WHOIS lookup was performed to gather domain registration data including:
- **Domain Name:** mzansipay.com
- **Creation Date:** 2020-05-16
- **Registrar:** Hosting Concepts B.V. d/b/a Registrar.eu
- **Domain Status:** pendingTransfer
- **Admin details:** Redacted for privacy

The domain was found to have been active since 2020, indicating persistent long-term usage rather than a short-lived throwaway domain.

### Step 5 — SSL Certificate Investigation
Historical HTTPS certificate records were examined. The SSL certificates revealed:
- Certificate issuer: **Let's Encrypt Authority X3**
- Multiple certificate subjects including `www.admin.bruweb21.cpt.we.co.za` and `t.eko.co.za`
- Certificate fingerprints and thumbprints for forensic tracing
- Validity periods confirming sustained hosting activity over multiple years

Certificate reuse across multiple domain subjects is a strong indicator of shared hosting infrastructure commonly used in malicious campaigns.

### Step 6 — Subdomain Enumeration
VirusTotal identified multiple subdomains associated with the investigated domain, including:
- `www.admin.bruweb21.cpt.we.co.za`
- `t.eko.co.za`
- `adcosber.co.za`
- `7.adcosber.co.za`
- `t.adcosber.co.za`

The presence of several operational subdomains suggests the infrastructure supports multiple services simultaneously, which is typical of phishing hosting environments that serve different campaign pages or email systems.

### Step 7 — Infrastructure Relationship Graph Analysis
The VirusTotal graph tool was used to visualize relationships between the domain, its IP resolutions, SSL certificates, and subdomains. The graph revealed:
- Multiple IP resolution nodes connected to the domain
- Historical SSL certificate nodes shared across several domains
- Subdomain clusters linked to the central domain
- 11/93 detection score visible on the central node

This visualization confirmed that the domain is not an isolated system but forms part of a broader interconnected digital infrastructure.

---

## Summary of Findings

| Indicator | Finding |
|---|---|
| Security Vendor Detections | 11 out of 93 vendors flagged as malicious |
| IP Address | 41.185.8.219 (centralized hosting) |
| Domain Age | Active since May 2020 |
| Subdomains Found | Multiple operational subdomains identified |
| SSL Certificate History | Persistent hosting confirmed across multiple years |
| Infrastructure Relationships | Linked to multiple domains and IP addresses |
| Threat Classification | Phishing / Malware distribution |

---

## Threat Assessment

Based on the collected OSINT evidence, the investigated domain demonstrates characteristics consistent with phishing or malware delivery campaigns. The combination of multiple security vendor detections, persistent infrastructure, operational subdomains, and interconnected relationship graphs suggests this domain is part of a **coordinated malicious campaign** rather than an isolated incident.

**Threat Severity: HIGH RISK**

Potential attack objectives include:
- Credential harvesting
- Phishing page hosting
- Malicious file distribution
- Financial fraud targeting organizations

---

## Security Recommendations

Organizations can reduce exposure to similar threats by implementing the following measures:

- Deploy advanced email filtering to block phishing domains
- Implement domain reputation monitoring using threat intelligence feeds
- Enforce multi-factor authentication (MFA) on all sensitive systems
- Conduct regular cybersecurity awareness training for employees
- Monitor DNS queries for connections to suspicious infrastructure
- Maintain updated blocklists of malicious domains
- Integrate threat intelligence platforms into incident response workflows

---

## Key Takeaway

This investigation demonstrates that passive OSINT techniques using publicly available tools like VirusTotal can effectively uncover suspicious cyber infrastructure, trace attacker patterns, and assess threat severity — all without performing any active intrusion or unauthorized access.

Proactive threat intelligence monitoring is essential for modern cybersecurity defense.

---

*Investigation conducted using passive OSINT methods only. No active exploitation or unauthorized access was performed.*
