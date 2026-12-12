# Contract-to-Invoice Automation Agent

**An Enterprise Agentic AI System for Intelligent Contract Processing and Automated Billing**

An enterprise AI agent built on **Kogo OS** that automates end-to-end invoice generation from unstructured staffing contracts (PDF/SOW) and workforce spreadsheets (Excel/CSV).

Combining LLM-based extraction, deterministic rule validation, modular skill orchestration, and persistent memory, the system streamlines invoice preparation while maintaining calculation accuracy, transparency, and auditability.

---

## Overview

### Business Problem

In HR and staffing operations, monthly client invoicing requires cross-referencing complex Statement of Work (SOW) clauses against constantly changing employee records.

Manual processing introduces several operational challenges:

- **Time-intensive workflows:** Hours spent reviewing contracts and reconciling workforce records.
- **Calculation inconsistencies:** Errors in tiered headcount fees, referral splits, and currency conversions.
- **Limited traceability:** Difficulty maintaining consistent audit trails when employee statuses and billing rules change mid-month.

### Solution

The Contract-to-Invoice Agent automates this workflow through 20 modular skills orchestrated on Kogo OS, combining document intelligence, business-rule mapping, automated calculations, persistent memory, and Human-in-the-Loop (HITL) validation.

---

## System Architecture

### End-to-End Processing Pipeline

```mermaid
flowchart TD
    A["Contract PDF / SOW"] --> B["PDF Extractor<br/>OCR Fallback"]
    C["Workforce Excel / CSV"] --> D["Excel Extractor<br/>Data Normalizer"]

    B --> E["Rule Extractor"]
    E --> F["Rules Structurer"]
    D --> G["Rule Mapper"]
    F --> G

    H[("Four-Tier SQLite Memory")] <--> G

    G --> I["Time-Series Headcount"]
    G --> J["Fee Calculator"]
    I --> J
    J --> K["Payment Splitter"]

    K --> L["Invoice Validator"]
    L --> M{"HITL Review Required?"}

    M -->|Yes| N["Human Review"]
    N --> O["Invoice Generation"]
    M -->|No| O

    O --> P["HTML / DOCX / PDF Invoice"]
    O --> Q["Audit Report"]
```

---

## Core Pipeline

### 01. Document Ingestion & Normalization

Processes unstructured contracts and workforce datasets into standardized information.

- `pdf_extractor` – Extracts contract content with OCR fallback.
- `excel_extractor` – Processes employee workbooks and CSV files.
- `data_normalizer` – Standardizes inconsistent workforce records.

### 02. Rule Extraction & Mapping

Converts contractual billing clauses into structured rules and maps employee records to the applicable conditions.

- `rule_extractor` – Identifies billing clauses and contractual conditions.
- `rules_structurer` – Converts extracted rules into canonical structures.
- `rule_mapper` – Matches employee records against applicable contract rules.

### 03. Time-Series Headcount & Fee Computation

**OSS – Operations Support Services**

- Tracks monthly active employee headcount using `time_series`.
- Applies contract-defined tiered monthly management fees.

**TA – Talent Acquisition**

- Calculates placement fees based on CTC and role category.
- Handles Referral vs. GDC sourcing classifications.
- Splits payments into Sourcing, Acceptance, and Balance tranches.
- Applies USD-to-INR currency conversion.

Key skills: `fee_calculator`, `payment_splitter`, `time_series`.

### 04. Validation & Audit Reporting

Ensures invoice calculations comply with contractual conditions.

- `invoice_validator` – Validates line-item calculations against contract rules.
- HITL checkpoints – Escalates low-confidence mappings for human verification.
- `invoice_visual_formatter` – Generates formatted invoice documents.
- `audit_skill` – Produces detailed calculation and validation records.

---

## Persistent Memory Architecture

### Four-Tier SQLite Memory Engine

Implemented through `memory/mem_store.py`, the system uses a persistent SQLite memory architecture with full-text search to retain business context across invoice processing sessions.

| Memory Layer | Responsibility |
|---|---|
| **Static Memory** | Stores versioned canonical business rules, fee tables, and approved column schemas. |
| **Dynamic Memory** | Maintains session-isolated intermediate pipeline artifacts with automatic 72-hour expiry. |
| **Learned Memory** | Promotes verified mappings and rule patterns from Dynamic Memory after confidence reaches ≥ 0.9 and human sign-off. |
| **Problem Memory** | Records edge cases, calculation anomalies, and parsing issues to prevent recurring errors. |

This architecture reduces repeated interpretation of contractual rules and enables the system to reuse verified business knowledge.

---

## Technology & Capabilities

| Component | Technology / Approach |
|---|---|
| Agent Orchestration | Kogo OS |
| Document Intelligence | PDF Extraction, OCR |
| Language Processing | LLM-based Extraction |
| Data Processing | Excel, CSV |
| Business Logic | Deterministic Rule Validation |
| Persistent Storage | SQLite |
| Memory Retrieval | Full-Text Search |
| Human Verification | HITL |
| Document Generation | HTML, DOCX, PDF |

---

## Inputs & Outputs

### Input Data

| Input | Description |
|---|---|
| `data/sample_contract.md` | Sample SOW containing OSS tiers, TA fee percentages, tranche schedules, and FX terms. |
| `data/sample_workforce.csv` | Synthetic employee roster containing joining/exit dates, CTC, role, and sourcing channel. |

PDF and Excel formats are also supported.

### Generated Outputs

| Output | Description |
|---|---|
| `outputs/sample_invoice.html` | Formatted HTML invoice. |
| `outputs/sample_invoice.docx` | Editable Word invoice. |
| `outputs/sample_invoice.pdf` | PDF invoice. |
| `reports/agent_report.md` | Detailed audit report covering rule matches, tranche splits, and validation checks. |

---

## Project Structure

```text
contract-to-invoice-agent/
│
├── skills/                  # 20 modular Kogo OS skills
│   ├── ingestion/
│   ├── extraction/
│   ├── mapping/
│   ├── calculation/
│   └── validation/
│
├── memory/
│   └── mem_store.py         # Four-tier SQLite memory engine
│
├── data/
│   ├── sample_contract.md
│   └── sample_workforce.csv
│
├── outputs/
│   └── sample_invoice.md
│
├── reports/
│   └── agent_report.md
│
└── README.md
```

---

## Known Limitations & Future Enhancements

### Current Limitations

**Balance Tranche Billing Timing**

Currently, the `payment_splitter` skill triggers the final Balance tranche in the same billing month as the employee's joining date rather than deferring it to the post-probation milestone month.

### Planned Enhancements

- Refine tranche-offset logic to support post-probation billing milestones.
- Develop a lightweight interactive web dashboard for finance reviewers.
- Extend Human-in-the-Loop validation through a dedicated review interface.

---

## Disclaimer

All contracts, employee records, and financial figures in this repository use anonymized, synthetic data created strictly for demonstration purposes.

---

**Built with Kogo OS | Agentic AI · Intelligent Automation · Enterprise Workflows**
