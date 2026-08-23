# Fraud Detection & AML Compliance Platform

> Real-time financial fraud detection with built-in AML/CFT/TRACFIN/KYC compliance checks.

⚠️ **Data confidentiality**: originally built on proprietary BEAC
transaction data. Real data is **not included** in this repository — the
public version should run on a synthetic transaction dataset. See
[Data](#data).

## Business Problem

Banks must detect suspicious financial activity in near real time while
staying compliant with anti-money-laundering and counter-terrorism
financing regulations (AML, CFT, TRACFIN, KYC). Manual review alone
doesn't scale to transaction volumes, and compliance checks are often
handled by disconnected tools.

## Solution

An application that scores transactions for anomalous behavior using
Isolation Forest, paired with 5 regulatory compliance modules (AML, CFT,
TRACFIN, KYC) and an interactive Plotly dashboard for investigators.

## Architecture

```mermaid
flowchart LR
    A[Transaction data] --> B[Isolation Forest<br/>anomaly scoring]
    B --> C[Compliance modules<br/>AML · CFT · TRACFIN · KYC]
    C --> D[(SQLite)]
    C --> E[Plotly Dashboard]
```

## Tech Stack

- **Language**: Python
- **Modeling**: Scikit-learn (Isolation Forest)
- **Frontend**: Streamlit, Plotly
- **Storage**: SQLite

## Data

- Original data: proprietary BEAC transaction data (**not published**)

## Methodology

1. Preprocess transaction data (amounts, parties, timing, patterns)
2. Score transactions for anomalies with Isolation Forest
3. Apply 5 compliance modules covering AML, CFT, TRACFIN and KYC checks
4. Surface flagged transactions and compliance status on a Plotly
   dashboard
5. Persist transactions, scores and compliance flags in SQLite

## Results

- Deployed with an integrated database for operational use

## Future Improvements

- Report precision/recall and false-positive rate on a labeled or
  simulated fraud dataset
- Add case management workflow for investigators (assign, resolve, audit
  trail)
- Add alerting (email/webhook) for high-severity flags

## Author

**Vincent Loïc Monti**
[LinkedIn](https://www.linkedin.com/in/vincent-lo%C3%AFc-monti-981641388/) · [loicmonti318@gmail.com](mailto:loicmonti318@gmail.com)
