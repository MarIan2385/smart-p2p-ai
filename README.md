# Smart P2P AI

Final project for the Building AI course

## Summary

Smart P2P AI is an intelligent system designed to automate Procure-to-Pay (P2P) processes. It uses AI to validate suppliers, analyze quotes, and match invoices with purchase orders, reducing manual effort, improving accuracy, and increasing operational efficiency.

---

## Background

Procure-to-Pay processes are often manual, repetitive, and prone to errors. Companies face inefficiencies in validating suppliers, checking quotes, and matching invoices.

Key problems:
* Manual PO creation based on quotes
* Time-consuming invoice matching (price, quantity, description)
* Risk of errors and fraud (duplicate invoices, wrong suppliers)
* Lack of standardization and scalability

My motivation comes from my experience in procurement and finance (Accounts Payable and Accounts Receivable), where these inefficiencies are common and costly.

---

## How is it used?

The system automates the P2P workflow step by step:

1. Supplier validation using supplier name and VAT ID
2. Quote analysis using NLP (price, quantity, description)
3. Automatic PO creation if business conditions are met
4. Invoice matching with Purchase Orders:
   - Price (with tolerance, e.g. ±10%)
   - Quantity
   - Product/service description
5. Decision engine:
   - High confidence → automatic processing
   - Medium confidence → manual review
   - Low confidence → investigation
6. Fraud detection (duplicate invoices, anomalies)
7. Continuous learning from user feedback

The solution is intended for procurement teams, sourcing teams, and accounts payable departments in corporate environments.

---

## Data sources and AI methods

### Data sources

* Supplier master data (supplier name, VAT ID)
* Historical Purchase Orders
* Quotes and invoices (PDF, email)
* ERP systems (e.g. SAP)

### AI methods

* Natural Language Processing (NLP) for extracting information from documents
* Classification models to determine confidence levels
* Anomaly detection for fraud and risk identification
* Hybrid rule-based and machine learning approach

---

## Challenges

This project does not fully solve:
* Data quality issues in ERP systems
* Complex or ambiguous invoices
* Supplier inconsistencies across regions

Ethical considerations:
* Risk of over-automation without human supervision
* Potential bias in historical data
* Need for transparency in AI-supported decisions

---

## What next?

Future improvements could include:
* Integration with real ERP systems (SAP, Oracle)
* Advanced fraud detection models
* Real-time dashboards and analytics
* Predictive procurement analytics
* Full automation of sourcing decisions

To further develop the solution, additional skills in Python, data engineering, APIs, and cloud systems would be beneficial.

---

## Acknowledgments

* Inspired by real-world procurement and finance processes
* Based on concepts learned during the Building AI course by University of Helsinki and Reaktor

