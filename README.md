# Week 4: Black-Box Penetration Test — Mediroza General Hospital

## Overview
A full black-box penetration test against a hospital's public-facing web application, carried out under written authorization as part of my cybersecurity internship. The engagement covered reconnaissance, exploitation, data extraction, and a deeper data-exposure analysis, all within strict rules of engagement (no social engineering, no denial of service, domain-only scope).

| Milestone | Objective |
|-----------|-----------|
| **M1** | Initial Access — exploit the website to retrieve confidential patient lab reports |
| **M2** | Data Extraction — crack the encryption protecting the retrieved files |
| **M3** | Critical Exposure — uncover further sensitive data exposed on the server |
| **M4** | Deliver a professional penetration testing report |

## Why This Matters
- **Real-world impact:** Demonstrates how a single input-validation flaw can cascade into full compromise of sensitive data.
- **Healthcare context:** Shows why web application security is critical in sectors handling protected health information.
- **End-to-end pentest lifecycle:** Covers recon, exploitation, data recovery, and professional reporting — the full engagement workflow.
- **Responsible disclosure mindset:** Reinforces the importance of documenting evidence and impact clearly for a client, not just "breaking in."

## Authorization and Scope
- Full black-box penetration test conducted with **written authorization** from the client, limited strictly to the target domain.
- **Rules of engagement:** No social engineering, no denial of service, no testing outside agreed scope.
- All patient and staff data encountered during testing is treated as confidential and is not reproduced here in full — only summarized to describe the nature and severity of the exposure.

## Methodology and Tools
| Phase | Tools |
|-------|-------|
| Reconnaissance | whois, nslookup, whatweb, wafw00f, theHarvester |
| Initial Access | Manual authentication testing, SQL injection |
| Data Extraction | PDF password recovery tooling |
| Deeper Exposure Analysis | Manual file/path analysis, curl, FTP banner grabbing |

## Key Findings

| ID | Finding | Risk |
|----|---------|------|
| F1 | SQL injection authentication bypass on the patient portal login | **Critical** |
| F2 | Weak password protection on confidential patient lab report PDFs | **High** |
| F3 | Publicly accessible legacy database backup exposing staff and shareholder data | **Critical** |
| F4 | Verbose error/WAF disclosure pages | Low |
| F5 | Public DNS/WHOIS/OSINT footprint | Informational |

**Overall risk: Critical.** A single unsanitized login field allowed complete authentication bypass with no valid credentials, exposing confidential patient health records. A separate exposed legacy backup file independently disclosed the hospital's full staff directory (including salaries and national ID numbers) and shareholder register.

## Recommendations
1. Fix the SQL injection immediately using parameterized queries / prepared statements.
2. Remove the exposed backup file and audit for other legacy files in public directories.
3. Store backups outside the web root with access controls and encryption.
4. Replace password-only PDF protection with stronger, system-generated credentials or an authenticated delivery portal.
5. Notify affected patients and staff per applicable data protection obligations.
6. Conduct regular independent penetration testing and re-test after remediation.

## Key Skills Demonstrated
Black-box web application testing, SQL injection exploitation, authentication bypass analysis, encrypted file recovery, sensitive data exposure analysis, risk rating, and professional penetration testing report writing.

## Disclaimer
This project was conducted in a controlled training environment against a client-authorized target, for educational purposes only. All patient and staff data referenced are part of a fictional training scenario. Never apply these techniques to any system without explicit written permission from the owner.
