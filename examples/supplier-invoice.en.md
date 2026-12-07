# Example: supplier invoice matching

[简体中文](supplier-invoice.md) · [Home](../README.en.md)

> A public summary of an actual WorkBuddy product exercise using fictional business inputs. No real company's financial data or realized savings are represented. This is a rewritten summary, not the original report or project archive.

## Starting point: an unclear AI request

A business team wants AI to reduce manual supplier invoice matching but provides no detailed process or baseline. The agent interviews the user, compares alternatives, and produces a conditional V1 assessment.

## V2: new evidence changes the approach

Simulated inputs: about 1,800 invoices per month, four part-time contributors, and 160 total labor hours per month. A sample of 200 invoices is reviewed; the ERP already has some matching functionality.

| Sample category | Count | Share |
|---|---:|---:|
| Exact match under existing rules | 110 | 55% |
| Potential for deterministic rules (partial receipts, combined invoices, tolerances) | 45 | 22.5% |
| Semantic mapping of descriptions, specifications, and units | 30 | 15% |
| Supplier invoicing errors | 15 | 7.5% |

The agent prioritizes ERP configuration and process governance. The 77.5% combined share represents potential rule coverage in the sample, not an observed release rate. Economics still depend on labor distribution, configuration cost, and approvals.

## V3: another session revises the decision

After project registration, a fresh session takes over, reads the project state and artifacts, detects a historical benefit calculation error, and proposes next actions. Further simulated evidence is supplied:

| Category | Monthly labor |
|---|---:|
| Exact matches | 35 h |
| Tolerances and combinations | 35 h |
| Semantic mapping | 72 h |
| Supplier errors | 18 h |
| Total | 160 h |

Semantic cases account for 15% of invoice volume but 45% of labor, contradicting the prior assumption that labor followed volume. ERP configuration capabilities are confirmed. The business owner approves an offline validation scope of 200 de-identified invoices, two weeks, and a CNY 3,000 cap; production changes remain unapproved.

The new decision retains ERP rules as the main route while considering controlled validation of AI assistance. The agent preserves V2, registers V3 independently, and drafts a validation plan linked to V3.

## Validation draft

- Track A: offline rule dry-run, measuring matches and errors.
- Track B: compare manual and AI-assisted handling for semantic cases, including time and quality.
- Formal targets and thresholds require business-owner confirmation; unapproved targets remain unset.
- No production writes, automatic releases, or postings. Registering a draft is not execution authorization.

## What the exercise supports

Evidence supports demand discovery, alternatives analysis, structured validation, evidence-driven revisions, project registration, and cross-session continuation. The actual business validation was not executed, and no savings were measured. The exercise also exposed version-overwrite and benefit-calculation issues; later revisions preserved artifacts and corrected some errors. Business and human review remain necessary.
