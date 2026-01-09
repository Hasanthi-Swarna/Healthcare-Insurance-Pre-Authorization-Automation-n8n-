# Healthcare Insurance Pre-Authorization Automation (n8n)

## Overview
This project redesigns a broken hospital operational workflow — **Insurance Verification & Pre-Authorization** — using automation and AI-assisted decision support. The objective is to reduce manual effort, approval delays, preventable claim denials, and revenue leakage, while ensuring that final decisions remain human-controlled.

The repository contains:
- A conceptual problem explanation document describing the workflow and redesign
- An importable n8n workflow demonstrating how the redesign can be automated

This project is intended as a systems design and automation exercise, not a production-ready healthcare system.

---

## Problem Context
In many hospitals, insurance verification and pre-authorization is still handled manually across multiple insurer portals, emails, and spreadsheets. This results in:
- Admission delays
- High manual workload
- Limited visibility into request status
- Avoidable claim denials
- Poor patient experience

The redesigned workflow shifts the process from reactive and manual to proactive and automated, while remaining realistic about healthcare constraints.

---

## Persona Chosen
Insurance Verification & Pre-Authorization Team

This team operates at the intersection of patient admissions, clinical documentation, and billing and revenue cycle management. Inefficiencies at this stage have direct downstream operational and financial impact.

---

## Repository Structure
healthcare-preauth-automation/
├── README.md
├── Healthcare_Workflow_Problem_Explanation.docx
└── Insurance_PreAuth_n8n_Workflow.json

---

## File Descriptions

### Healthcare_Workflow_Problem_Explanation.docx
This document explains:
- The current end-to-end workflow
- Key operational pain points
- The redesigned workflow using AI and automation
- Assumptions made during redesign
- Expected real-world impact

Technical implementation details are intentionally excluded to allow independent review of the problem framing.

---

### Insurance_PreAuth_n8n_Workflow.json
This is an importable n8n workflow representing the automated implementation of the redesigned process.

High-level workflow logic:
- Monitor new insurance document uploads
- Validate file format (PDF only)
- Extract text from uploaded documents
- Use AI to extract structured insurance details
- Predict pre-authorization risk
- Append results to a centralized tracking sheet
- Log errors without interrupting the workflow

Placeholders are used for Google Drive folder IDs, Google Sheets document IDs, and AI credentials. These must be configured after importing the workflow into n8n.

---

## AI Usage (Explicit Disclosure)
AI is used only for extracting structured data from unstructured insurance documents, identifying potential approval risks based on observable patterns, and supporting operational decision-making.

AI does not approve or reject insurance requests, make clinical or financial decisions, or replace human staff. All final decisions remain human-controlled.

---

## Assumptions
- A basic Hospital Information System (HIS/EMR) exists
- Historical insurance or claim data is available, even if unstructured
- Insurers may not expose APIs; semi-automated communication is acceptable
- Human override is always available

---

## How to Use This Repository
1. Review Healthcare_Workflow_Problem_Explanation.docx to understand the workflow redesign
2. Import Insurance_PreAuth_n8n_Workflow.json into n8n
3. Replace placeholder IDs and credentials
4. Modify nodes, prompts, or logic as required
5. Export the updated workflow if needed

---

## Disclaimer
This project is a conceptual and educational automation design. It is not intended for direct deployment in a real healthcare environment without proper regulatory review, security controls, and stakeholder validation.

---

## Author
Created as part of a healthcare workflow redesign and automation exercise.
