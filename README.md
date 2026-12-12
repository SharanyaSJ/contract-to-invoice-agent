Contract-to-Invoice Automation Agent
An enterprise AI agent built on Kogo OS that automates end-to-end invoice generation from unstructured staffing contracts (PDF/SOW) and workforce spreadsheets (Excel/CSV). By combining LLM-based extraction with deterministic rule validation and persistent memory, the system cuts invoice preparation time by ~90% while maintaining full auditability.

Business Problem
In HR and staffing operations, generating monthly client invoices requires cross-referencing dense Statement of Work (SOW) clauses against dynamic employee trackers. Manual processing leads to:

High turnaround times (hours per billing cycle)

Calculation errors across tiered headcount fees, referral splits, and currency conversions

Inconsistent audit trails when rules or employee statuses change mid-month

Architecture & Pipeline
The agent orchestrates 20 modular skills across ingestion, rule mapping, calculation, and human-in-the-loop (HITL) verification:                                                                       
[Contract PDF / SOW] ──▶ pdf_extractor (with OCR fallback) ──▶ rule_extractor & rules_structurer
                                                                          │
[Workforce Excel/CSV] ─▶ excel_extractor & data_normalizer ───────▶ rule_mapper ◀──▶ [4-Tier SQLite Memory]
                                                                          │
                                                            ┌─────────────┴─────────────┐
                                                            ▼                           ▼
                                                 time_series (Headcount)     fee_calculator & payment_splitter
                                                            │                           │
                                                            └─────────────┬─────────────┘
                                                                          ▼
                                                                  invoice_validator
                                                               (HITL on low confidence)
                                                                          │
                                                                          ▼
                                                     [HTML / DOCX / PDF Invoice + Audit Log]

Core Pipeline Stages
Document Ingestion & Normalization: Parses SOW contracts (pdf with OCR fallback) and standardizes messy employee spreadsheets (excel_extractor, data_normalizer).

Rule Extraction & Mapping: Extracts canonical billing rules (rule_extractor, rules_structurer) and maps each employee record to applicable contract clauses (rule_mapper).

Time-Series Headcount & Fee Computation:

OSS (Operations Support Services): Tracks monthly active headcount (time_series) and applies tiered monthly management pricing.

TA (Talent Acquisition): Calculates placement fees by CTC, role category, and Referral vs. GDC status, splitting payouts into Sourcing, Acceptance, and Balance tranches with USD-to-INR conversion (fee_calculator, payment_splitter).

Validation & Audit Reporting: Verifies line-item math against contract constraints (invoice_validator), triggers Human-in-the-Loop review when mapping confidence drops, and outputs multi-format invoices alongside a full audit trail (invoice_visual_formatter, audit_skill).

4-Tier Persistent Memory (mem_store.py)
Rather than statelessly re-interpreting contracts on every run, the agent uses a SQLite memory store with full-text search:

Static Memory: Versioned canonical business rules, fee tables, and approved column schemas.

Dynamic Memory: Session-isolated workspace for intermediate pipeline artifacts (auto-expires after 72 hours).

Learned Memory: Verified mappings and rule patterns promoted from Dynamic memory once confidence reaches >= 0.9 with human sign-off.

Problem Memory: Logs edge cases (e.g., total TA fees falling below advance payouts) and parsing anomalies to prevent repeat errors.

Inputs & Outputs
Inputs
data/sample_contract.md (or .pdf) — Statement of Work containing OSS tiers, TA fee percentages, tranche schedules, and FX terms.

data/sample_workforce.csv (or .xlsx) — Employee roster with joining/exit dates, CTC, role, and sourcing channel (Referral vs. GDC).

Outputs
outputs/sample_invoice.html / .docx / .pdf — Formatted, itemized client invoice.

reports/agent_report.md — Line-by-line audit log detailing rule matches, tranche splits, and validation checks.

Project Structure
contract-to-invoice-agent/
├── skills/                  # 20 modular Kogo OS skills (ingestion, mapping, math, audit)
├── memory/
│   └── mem_store.py         # 4-tier SQLite memory engine (Static, Dynamic, Learned, Problem)
├── data/
│   ├── sample_contract.md   # Anonymized SOW contract rules
│   └── sample_workforce.csv # Synthetic employee dataset
├── outputs/
│   └── sample_invoice.md    # Generated invoice output
├── reports/
│   └── agent_report.md      # Calculation audit & validation summary
└── README.md
Known Limitations & Roadmap
Balance Tranche Billing Timing: Currently, the payment_splitter skill triggers the final Balance tranche in the same billing month as the employee's joining date rather than deferring it to the post-probation milestone month. Updating the tranche offset rule in payment_splitter is the next planned refinement.

Interactive Review UI: Wrapping the HITL validation checkpoints in a lightweight web dashboard for finance reviewers.

Disclaimer
All contracts, employee records, and financial figures in this repository use anonymized, synthetic data created strictly for demonstration purposes.
