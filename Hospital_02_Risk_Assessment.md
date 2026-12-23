# 02 - Risk Assessment
### Person 2 – Threat & Risk Analyst | Phase: Risk Analysis

> Based on the Assets table produced by Person 1 (see `01_Organization_Profile.md`)
> Risk scoring in this document follows the **CVSS v3.1 (Common Vulnerability Scoring System)** methodology.

---

## 1. Asset Coverage Cross-Check

| Department | Asset (from Person 1) | Covered by Threat ID |
|---|---|---|
| Patient Records & Admissions | Admissions Workstations | T1, T2 |
| Patient Records & Admissions | EHR Database | T3, T9, T6 |
| Patient Records & Admissions | Admission/Discharge System | T3, T5 |
| Patient Records & Admissions | Patient ID Documents | T3, T9 |
| Medical & Clinical Staff | Clinical Workstations | T1, T2, T6 |
| Medical & Clinical Staff | Networked Medical Devices | **T10 (Medical IoT Compromise)**, T8 |
| Medical & Clinical Staff | PACS Imaging System | T3, T6 |
| Medical & Clinical Staff | Treatment Notes & Prescriptions | T3, T9 |
| Pharmacy | Pharmacy Workstations | T1, T6 |
| Pharmacy | Pharmacy Management System | T3, T5, T9 |
| Pharmacy | Controlled Substance Records | T3, T9 |
| IT & Network Infrastructure | Domain Controller | T7, T4 |
| IT & Network Infrastructure | Hospital Network | T8, T10 |
| IT & Network Infrastructure | Backup Systems | T6 |
| IT & Network Infrastructure | Administrator Credentials | T1, T4, T7 |
| Finance & Billing | Billing Workstations | T1, T2 |
| Finance & Billing | Billing & Insurance Database | **T5 (SQL Injection)**, T3 |
| Finance & Billing | Payment Gateway Credentials | T1, T4 |

✅ **Result:** All assets identified by Person 1 have at least one corresponding threat scenario below.

---

## 2. Threat Catalog (Threat IDs)

| ID | Threat | Primary Target |
|---|---|---|
| T1 | Phishing Attack | Hospital staff credentials (all departments) |
| T2 | Weak Password Attack (Brute Force) | Staff accounts / workstations |
| T3 | Unauthorized Access (Misconfigured Permissions) | EHR, PACS, pharmacy records, billing data |
| T4 | Credential Theft / Privilege Escalation | Admin & service credentials |
| T5 | SQL Injection | Web application connected to the Patient Billing/Admission Database |
| T6 | Malware / Ransomware | All workstations, servers, backups — directly threatens patient care continuity |
| T7 | Domain Controller Compromise | Active Directory infrastructure |
| T8 | Network Sniffing / Man-in-the-Middle | Hospital network, including medical device traffic |
| T9 | Insider Threat | Unauthorized staff snooping on patient records (HIPAA/privacy violation) |
| T10 | Medical IoT Device Compromise | Networked infusion pumps, patient monitors, and other connected medical equipment |

---

## 3. CVSS-Based Risk Scoring

| CVSS Score | Severity |
|---|---|
| 0.1 – 3.9 | Low |
| 4.0 – 6.9 | Medium |
| 7.0 – 8.9 | High |
| 9.0 – 10.0 | Critical |

| ID | Threat | Attack Vector | Attack Complexity | Privileges Required | User Interaction | CVSS Base Score | Severity |
|---|---|---|---|---|---|---|---|
| T1 | Phishing Attack | Network | Low | None | Required | 8.1 | High |
| T2 | Weak Password Attack | Network | Low | None | None | 8.8 | High |
| T3 | Unauthorized Access | Network | Low | Low | None | 8.2 | High |
| T4 | Credential Theft / Privilege Escalation | Network | Low | Low | None | 8.8 | High |
| T5 | SQL Injection | Network | Low | None | None | 9.8 | **Critical** |
| T6 | Malware / Ransomware | Network | Low | None | Required | **9.1** | **Critical** |
| T7 | Domain Controller Compromise | Network | High | High | None | 8.4 | High |
| T8 | Network Sniffing / MITM | Adjacent Network | High | None | None | 5.9 | Medium |
| T9 | Insider Threat | Local | Low | Low | None | 7.7 | High |
| T10 | Medical IoT Device Compromise | Adjacent Network | Low | None | None | **9.0** | **Critical** |

> **Note on T6 and T10:** these two threats are scored at the highest severity in this environment specifically because their impact extends beyond data loss — a ransomware outage or a compromised infusion pump/monitor can directly disrupt or endanger patient care, which is treated as an aggravating factor unique to healthcare risk assessment.

---

## 4. Threat Details & Impact

| ID | Threat | Target | Impact |
|---|---|---|---|
| T1 | Phishing Attack | Staff login credentials | Credential theft leading to unauthorized access to clinical or billing systems |
| T2 | Weak Password Attack | Staff accounts | Device compromise and access to local/shared clinical files |
| T3 | Unauthorized Access | EHR, PACS, pharmacy and billing data | Breach of patient confidentiality, tampering with medical or billing records |
| T4 | Credential Theft / Privilege Escalation | Admin credentials | Full compromise of hospital IT infrastructure |
| T5 | SQL Injection | **The patient billing/admission web application**, not the database engine directly | Theft or manipulation of patient and insurance data, legal liability under healthcare data protection regulations |
| T6 | Malware / Ransomware | All workstations, servers, backups | Encryption of EHR and clinical systems, potential delays or cancellations of patient treatment |
| T7 | Domain Controller Compromise | Active Directory | Full control over network, accounts, and permissions |
| T8 | Network Sniffing / MITM | Data in transit, including medical device telemetry | Interception of credentials and patient monitoring data |
| T9 | Insider Threat | Patient records, prescriptions | Unauthorized staff viewing or leaking patient data without clinical justification |
| T10 | Medical IoT Device Compromise | Infusion pumps, patient monitors | Manipulation or disruption of device readings/dosage — a direct patient safety risk, not only a data risk |

**On SQL Injection specifically:** the patient database itself is not directly exposed. The actual attack surface is the **patient portal / admission web application** that accepts input (search fields, registration forms) and passes it to SQL queries without proper sanitization — mitigation must target the application layer (input validation, parameterized queries), not just the database server.

**On Insider Threat specifically:** hospital staff routinely have legitimate access to patient records for clinical reasons, which makes this threat harder to detect than external attacks. It requires access logging ("who viewed which patient record and why") rather than perimeter controls alone — a standard requirement under healthcare data protection regulations (e.g., HIPAA-style audit trails).

**On Medical IoT Device Compromise specifically:** unlike standard IT assets, these devices directly interact with patient bodies (e.g., medication dosage, vital sign monitoring). A compromise here is a unique healthcare-sector risk with potential for direct physical harm, which is why it receives one of the highest CVSS scores in this assessment despite requiring no user interaction or special privileges to exploit if the device is exposed on an unsegmented network.

---

## 5. Mitigation Strategies

| ID | Threat | Mitigation Strategy |
|---|---|---|
| T1 | Phishing Attack | Security awareness training, email filtering, multi-factor authentication (MFA) |
| T2 | Weak Password Attack | Strong Password Policy + Account Lockout Policy enforced via GPO |
| T3 | Unauthorized Access | Active Directory with OUs, role-based NTFS/share permissions, regular access reviews |
| T4 | Credential Theft / Privilege Escalation | Tiered admin model, MFA for privileged/clinical admin accounts |
| **T5** | **SQL Injection** | Input validation, parameterized queries / prepared statements, Web Application Firewall (WAF), regular code review of patient-facing applications |
| T6 | Malware / Ransomware | Antivirus/EDR, network segmentation isolating clinical systems, regular **offline/air-gapped backups**, tested disaster recovery plan |
| T7 | Domain Controller Compromise | Restrict admin privileges, continuous monitoring, regular patch management |
| T8 | Network Sniffing / MITM | Network segmentation (separate VLAN for medical IoT devices), encryption of data in transit |
| **T9** | **Insider Threat** | Role-based access control, mandatory audit logging of all patient record access ("who viewed what, when"), periodic access reviews, staff confidentiality agreements |
| **T10** | **Medical IoT Device Compromise** | Dedicated isolated VLAN for medical devices, disabling unnecessary network services on devices, vendor firmware patching schedule, continuous network monitoring for anomalous device behavior |

---

## 6. Summary Table — Risk Priority (Ranked)

| Rank | Threat | CVSS Score | Severity |
|---|---|---|---|
| 1 | SQL Injection (T5) | 9.8 | Critical |
| 2 | Malware / Ransomware (T6) | 9.1 | Critical |
| 3 | Medical IoT Device Compromise (T10) | 9.0 | Critical |
| 4 | Weak Password Attack (T2) | 8.8 | High |
| 5 | Credential Theft / Privilege Escalation (T4) | 8.8 | High |
| 6 | Domain Controller Compromise (T7) | 8.4 | High |
| 7 | Unauthorized Access (T3) | 8.2 | High |
| 8 | Phishing Attack (T1) | 8.1 | High |
| 9 | Insider Threat (T9) | 7.7 | High |
| 10 | Network Sniffing / MITM (T8) | 5.9 | Medium |

---

**Deliverable Status:** Threat Analysis (CVSS-based) + Risk Assessment + Mitigation Table — Completed by Person 2

**Project Scope Note:** per the current project plan, this deliverable marks the end of this phase (pre-attack planning and risk analysis). No practical attack simulation is included in this version of the project.
