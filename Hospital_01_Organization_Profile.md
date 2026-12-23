# 01 - Organization Profile
### Person 1 – Organization Manager | Phase: Planning

---

## 1. Company Overview

| Field | Detail |
|---|---|
| **Organization Name** | MediCare General Hospital |
| **Industry** | Healthcare / Medical Services |
| **Size** | Medium-sized general hospital |
| **Core Business** | Providing inpatient and outpatient medical care, diagnostics, and treatment to patients |
| **Domain Name (for Active Directory)** | `medicare-hospital.local` |

MediCare General Hospital is a medium-sized healthcare facility that manages highly sensitive patient data, clinical operations, pharmacy services, and network-connected medical equipment. Unlike a typical corporate environment, a security failure here can directly affect patient safety and privacy, not only financial or reputational standing — making confidentiality, integrity, and especially **availability** of critical systems a top priority.

---

## 2. Departments Overview

| Department | Core Responsibility |
|---|---|
| **Patient Records & Admissions** | Managing patient registration, Electronic Health Records (EHR), and admission/discharge data |
| **Medical & Clinical Staff** | Diagnosis, treatment, and use of networked medical devices (monitors, infusion pumps, imaging) |
| **Pharmacy** | Managing medication dispensing, prescriptions, and controlled substance records |
| **IT & Network Infrastructure** | Managing hospital servers, network, medical IoT devices, PACS imaging systems, and backups |
| **Finance & Billing / Insurance** | Managing patient billing, insurance claims, and payment processing |

---

## 3. Assets per Department

### 3.1 Patient Records & Admissions
| Asset | Type |
|---|---|
| Admissions Workstations | Hardware |
| Electronic Health Records (EHR) Database | Data |
| Patient Admission/Discharge System | Application |
| Patient Identification Documents (scanned IDs, insurance cards) | Data |

### 3.2 Medical & Clinical Staff
| Asset | Type |
|---|---|
| Clinical Workstations (nursing stations, doctor terminals) | Hardware |
| Networked Medical Devices (infusion pumps, patient monitors) | Infrastructure (IoT) |
| PACS (Picture Archiving and Communication System) — medical imaging | Application/Data |
| Clinical Treatment Notes & Prescriptions | Data |

### 3.3 Pharmacy
| Asset | Type |
|---|---|
| Pharmacy Workstations | Hardware |
| Pharmacy Management System / Drug Inventory Database | Application/Data |
| Controlled Substance Dispensing Records | Data |

### 3.4 IT & Network Infrastructure
| Asset | Type |
|---|---|
| Domain Controller | Infrastructure |
| Hospital Network (switches, firewall, Wi-Fi for medical devices) | Infrastructure |
| Backup Systems | Infrastructure |
| Administrator Credentials & Security Tools | Data |
| Monitoring / Logging Systems | Application |

### 3.5 Finance & Billing / Insurance
| Asset | Type |
|---|---|
| Billing Workstations | Hardware |
| Patient Billing & Insurance Claims Database | Data |
| Payment Gateway Credentials | Data |

---

## 4. Asset Criticality Table

| Department | Asset | Criticality |
|---|---|---|
| Patient Records & Admissions | Admissions Workstations | Medium |
| Patient Records & Admissions | EHR Database | **Critical** |
| Patient Records & Admissions | Admission/Discharge System | High |
| Patient Records & Admissions | Patient ID Documents | High |
| Medical & Clinical Staff | Clinical Workstations | High |
| Medical & Clinical Staff | Networked Medical Devices | **Critical** |
| Medical & Clinical Staff | PACS Imaging System | High |
| Medical & Clinical Staff | Treatment Notes & Prescriptions | **Critical** |
| Pharmacy | Pharmacy Workstations | Medium |
| Pharmacy | Pharmacy Management System | High |
| Pharmacy | Controlled Substance Records | **Critical** |
| IT & Network Infrastructure | Domain Controller | **Critical** |
| IT & Network Infrastructure | Hospital Network | **Critical** |
| IT & Network Infrastructure | Backup Systems | High |
| IT & Network Infrastructure | Administrator Credentials | **Critical** |
| Finance & Billing | Billing Workstations | Medium |
| Finance & Billing | Billing & Insurance Database | High |
| Finance & Billing | Payment Gateway Credentials | High |

**Criticality Criteria:** In addition to standard Confidentiality/Integrity/Availability impact, hospital assets are also assessed for **Patient Safety Impact** — any asset whose failure could directly delay or disrupt patient care (e.g., networked medical devices, EHR, controlled substance records) is treated as Critical regardless of its data sensitivity alone.

---

## 5. Organizational Structure

```
                        ┌──────────────────────┐
                        │   Hospital Director   │
                        └───────────┬───────────┘
        ┌───────────┬───────────────┼───────────────┬───────────┐
        │            │               │               │            │
┌───────▼──────┐ ┌───▼────────┐ ┌───▼────┐   ┌───────▼──────┐ ┌───▼────────┐
│Patient Records│ │  Medical & │ │Pharmacy│   │ IT & Network │ │Finance &   │
│& Admissions   │ │  Clinical  │ │        │   │Infrastructure│ │Billing     │
└───────────────┘ └────────────┘ └────────┘   └──────────────┘ └────────────┘
```

This structure will later map onto **Organizational Units (OUs)** within Active Directory, should the project be extended to the implementation phase.

---

**Deliverable Status:** Organization Profile + Assets & Criticality Tables — Completed by Person 1
