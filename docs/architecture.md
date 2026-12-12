# WattSettler — proposed AWS architecture

WattSettler is planned on AWS to process uploaded meter data, billing statements and contract schedules for a defined settlement type. AWS Lambda calculates expected amounts from approved inputs and flags differences against the bill, while finance teams review every calculation before settlement action.

## Request flow

1. Meter data / statements / contracts
2. Amazon S3
3. Amazon Textract
4. Amazon Bedrock
5. Staff confirmation
6. AWS Lambda
7. Amazon DynamoDB
8. Finance review

## Services

### Amazon Bedrock

**Role:** Extract billing clauses

Reads contract schedules and amendments to propose rates, escalation formulas and adjustments, citing the source clause so finance staff can confirm or correct each term.

### Amazon Textract

**Role:** Read scanned statements

Extracts invoice line items, billing periods, quantities and amounts from scanned and PDF billing statements, keeping the page reference for each value.

### Amazon S3

**Role:** Store source files

Holds meter exports, billing statements and contract documents encrypted at rest with versioning, so every calculation links back to an unaltered source file.

### AWS Lambda

**Role:** Run settlement calculations

Normalises meter intervals to the billing period, recomputes expected amounts from confirmed tariffs and compares them with each invoice line within configured tolerances.

### Amazon DynamoDB

**Role:** Track exceptions and decisions

Stores settlement exceptions, confirmed tariff versions, reviewer decisions and audit events with fast reads for the review queue and variance reports.

### AWS KMS

**Role:** Manage encryption keys

Manages the keys that encrypt commercial contracts, invoices and meter data, with per-customer keys and access logged for every decrypt.

## Principles

- **Approved inputs only** — Calculations use tariffs your team has confirmed — never unreviewed AI output.
- **Traceable numbers** — Every expected amount links to its intervals, rates and source clauses.
- **Commercial data protected** — Contracts and invoices are encrypted and isolated per customer.

## Safeguards

- **Finance staff decide** — WattSettler flags differences. Your team reviews every calculation before any settlement action.
- **Tariffs confirmed first** — AI-extracted terms are proposals until a named reviewer confirms them against the contract.
- **Gaps stay visible** — Missing meter intervals are flagged and reported — never estimated or filled in silently.
- **Not legal advice** — Variance reports present evidence. Contract interpretation and disputes stay with your team and advisers.

## MVP scope

We start with a single settlement type — for example a fixed-rate PPA with annual indexation. Your team uploads meter data, billing statements and the contract schedule; WattSettler proposes tariffs for confirmation, calculates expected amounts and flags differences for review.

- Interval meter data upload and normalisation
- Scanned statement extraction
- Tariff extraction with staff confirmation
- Expected vs invoiced comparison
- Variance report export
