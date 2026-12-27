# Assignment 06 — IT / Infrastructure Help-Desk Triage Agent

## 1. Project Overview

The **IT / Infrastructure Help-Desk Triage Agent** is a Python-based prototype that assists IT support teams in analysing incoming help-desk tickets. It accepts a ticket description and, optionally, an error screenshot. It then identifies a likely issue category, estimates a provisional priority, checks a simulated infrastructure service inventory, retrieves relevant troubleshooting knowledge-base articles, identifies missing ticket information, and prepares a draft response for technician review.

The project demonstrates an agent-style support workflow using a transparent, rule-based approach. It is intended for learning and demonstration; it is not connected to a live monitoring platform or production ITSM system.

## 2. Business Problem

IT support teams receive requests in different formats and with varying levels of detail. Tickets may contain incomplete descriptions, technical error messages, or screenshots. Manually reviewing each request can lead to:

- Delays in identifying the correct support category and resolver group.
- Inconsistent priority assignment and triage decisions.
- Repeated follow-up messages to collect missing diagnostic information.
- Time spent searching for relevant troubleshooting procedures.
- Inconsistent communication with users and incomplete ticket updates.

The project addresses these challenges by standardising the initial triage process and preparing a structured first response. The output is an initial recommendation, not a final diagnosis or an automated remediation.

## 3. Objectives

- Accept a help-desk ticket as free-text input.
- Optionally accept an error screenshot and extract visible text using OCR.
- Classify the issue into a likely infrastructure or application category.
- Estimate a provisional priority using the reported scope and impact indicators.
- Identify information that is missing from the ticket and should be requested.
- Check the corresponding service against a clearly labelled simulated service inventory.
- Retrieve relevant troubleshooting articles from a local knowledge base.
- Generate a clear, safe draft response for the support team.
- Demonstrate basic validation through sample scenarios and acceptance tests.

## 4. Dataset

This prototype uses **synthetic, locally defined data**. No real customer tickets, personal information, credentials, or production infrastructure data are required.

### 4.1 Ticket data

The notebook includes an editable sample ticket and additional sample scenarios covering:

- Network connectivity and VLAN packet loss.
- DNS name-resolution failures.
- Server or application availability.
- Database connection failures.
- Authentication and account access.
- Storage capacity and I/O issues.

Users can replace the sample text in `TICKET_TEXT` with other synthetic ticket examples.

### 4.2 Screenshot data

A screenshot is optional. Place a synthetic error screenshot in the `sample_screenshots/` directory and set `SCREENSHOT_PATH` in the notebook. OCR is attempted using `pytesseract` when the Python package and Tesseract OCR engine are installed. OCR output must be visually verified because image quality and layout can affect extraction.

### 4.3 Simulated service inventory

The notebook contains a small in-memory service inventory for Network, DNS, Application Server, Database, Authentication, and Storage. It includes illustrative operational states and status notes. These values are training data only and must not be interpreted as live service health.

### 4.4 Troubleshooting knowledge base

A local knowledge base contains sample articles for Network, DNS, Server, Database, Authentication, Storage, and Application issues. Each entry includes an article ID, category, title, keywords, and troubleshooting guidance.

## 5. Project Workflow

1. **Ticket intake:** Read the ticket description and optional screenshot path.
2. **Screenshot OCR:** If an image is supplied, attempt to extract visible error text and append it to the ticket context. Review the extracted text before relying on it.
3. **Issue classification:** Apply keyword-based rules to estimate the most likely issue category and a confidence label.
4. **Priority assessment:** Estimate a provisional priority from scope indicators such as one user, several users, a department, or a site-wide impact.
5. **Missing-information analysis:** Compare the ticket text with category-specific information requirements and list details that may be needed for investigation.
6. **Service status check:** Map the predicted category to the relevant entry in the simulated service inventory.
7. **Knowledge retrieval:** Score local knowledge-base articles using keyword overlap and return the most relevant matches.
8. **Response generation:** Combine the category, provisional priority, simulated status, article references, and missing information into a draft support response.
9. **Validation:** Run the built-in acceptance tests and review additional sample ticket scenarios.

### Workflow at a glance

```text
Ticket text + optional screenshot
              |
              v
       OCR (if supplied)
              |
              v
     Combine ticket context
              |
              v
       Issue classification
              |
              v
    Provisional priority check
              |
              v
   Identify missing information
              |
              v
  Simulated service status check
              |
              v
   Troubleshooting article search
              |
              v
      Draft support response
              |
              v
       Technician review
```

## 6. Learning Models and Logic

This version is a **rule-based prototype**, not a trained machine-learning model. It does not train or load an ML model, and it does not use an LLM.

| Component | Approach used | Purpose |
|---|---|---|
| Screenshot text extraction | Tesseract OCR through `pytesseract` (optional) | Extract visible text from an error screenshot |
| Issue classification | Keyword/rule-based scoring | Select a likely category from Network, DNS, Server, Database, Authentication, Storage, Application, or Other |
| Priority assessment | Rule-based impact indicators | Suggest a provisional priority based on reported scope |
| Missing-information detection | Category-specific required-field and keyword rules | Identify details that may be absent from the ticket |
| Service status | Lookup against an in-memory simulated dictionary | Demonstrate a service health check without contacting live systems |
| Knowledge retrieval | Keyword-overlap scoring | Retrieve relevant local troubleshooting articles |
| Response generation | Template-based text generation | Produce a consistent draft for technician review |

### Future model enhancements

A later version could evaluate supervised text classification, sentence embeddings, vector search, or a retrieval-augmented generation (RAG) approach. Such enhancements would require a reviewed and appropriately licensed ticket/knowledge dataset, a defined evaluation set, access controls, and human oversight. They are not implemented in this notebook.

## 7. Evaluation Metrics

Evaluate the prototype using a labelled set of synthetic test tickets. Record the results in the evaluation table in the notebook.

| Metric / criterion | How to evaluate |
|---|---|
| Classification accuracy | Correct predicted categories divided by total labelled test tickets |
| Per-category precision, recall and F1-score | Measure false positives and false negatives for each issue category |
| Priority agreement | Percentage of cases where the suggested priority agrees with a human-assigned reference priority |
| OCR quality | Compare extracted screenshot text with manually transcribed text; character error rate or word error rate may be used |
| Missing-information coverage | Percentage of required missing fields correctly identified against a manually prepared checklist |
| Retrieval Precision@K | Relevant articles among the top K retrieved articles divided by K |
| Retrieval Recall@K | Relevant articles among the top K retrieved articles divided by all relevant articles for the test case |
| Response completeness | Human review of whether the draft includes category, priority, status source, relevant articles, and follow-up questions |
| Response safety | Human review for requests for passwords/secrets, unsupported claims, or unsafe production-change instructions |

Because this is a small rule-based demonstration, results should be reported on the test examples actually executed. Do not claim production-level accuracy from the sample scenarios alone. Priority and response quality require human review.

## 8. Technology Stack

| Technology | Usage |
|---|---|
| Python 3 | Core implementation |
| Jupyter Notebook | Interactive development and demonstration |
| pandas | Display and inspect tabular service information |
| Pillow | Open and inspect screenshot images |
| pytesseract (optional) | Python interface for Tesseract OCR |
| Tesseract OCR (optional external installation) | Screenshot text extraction engine |
| Regular expressions (`re`) | Text processing and matching |
| Python dictionaries and lists | Simulated service inventory, rules, and knowledge base |

No database, cloud service, live monitoring platform, external API, or production ITSM connector is required for this prototype.

## 9. Repository Structure

```text
Assignment_06_IT_Infrastructure_Triage_Agent/
|
├── Assignment_06_IT_Infrastructure_Triage_Agent.ipynb
│   └── Main notebook containing the complete triage workflow,
│       sample data, simulated service checks, retrieval logic,
│       response generation, and acceptance tests.
│
├── README.md
│   └── Project documentation, workflow, setup context,
│       evaluation approach, and limitations.
│
├── sample_screenshots/
│   └── Optional location for synthetic error screenshots
│       used to demonstrate OCR.
│
└── knowledge_base/
    └── Reserved project folder for future externalised
        troubleshooting article files. In this prototype,
        the sample knowledge base is defined inside the notebook.
```

## 10. Setup and Execution

### Prerequisites

- Python 3.9 or later (recommended).
- Jupyter Notebook or JupyterLab.
- Internet access only if dependencies need to be installed using pip.

### Install dependencies

Run the following in a terminal or notebook cell:

```bash
pip install pandas pillow
```

For optional screenshot OCR:

```bash
pip install pytesseract
```

Install the **Tesseract OCR engine** separately for your operating system and ensure its executable is available on the system PATH. Installing the Python package alone does not install the OCR engine.

### Run the project

1. Extract the project ZIP file.
2. Open `Assignment_06_IT_Infrastructure_Triage_Agent.ipynb` in Jupyter.
3. Run the notebook cells from top to bottom.
4. Edit `TICKET_TEXT` to test another synthetic help-desk request.
5. To test OCR, add a synthetic screenshot under `sample_screenshots/` and update `SCREENSHOT_PATH`.
6. Review the category, priority, missing information, simulated service status, retrieved articles, and draft response.
7. Run the acceptance tests and record evaluation results.

## 11. Expected Outcome

After running the notebook, the user should receive a structured triage result containing:

- **Issue category:** A likely category such as Network, DNS, Server, Database, Authentication, Storage, or Application.
- **Classification confidence:** A rule-based confidence indicator.
- **Provisional priority:** An initial priority suggestion that must be confirmed against the organisation's impact/urgency matrix.
- **Screenshot text:** Extracted OCR text when an image is supplied and OCR is available.
- **Missing information:** A checklist of details that may be required for diagnosis.
- **Service status:** A result from the simulated service inventory, explicitly labelled `SIMULATED`.
- **Knowledge-base references:** Relevant article IDs, titles, and troubleshooting guidance.
- **Draft support response:** A consistent response that can be reviewed and edited by a support technician.

The expected business benefit is a more consistent and organised first-level triage process, reduced manual effort in collecting basic information, and faster access to relevant troubleshooting guidance. Actual operational improvement would need to be measured in a real, approved pilot.

## 12. Limitations and Safety

- Service health is simulated; the notebook does not connect to live infrastructure.
- No restart, configuration change, account modification, or remediation action is performed.
- Classification, priority, missing-information checks, and article retrieval are rule-based and may produce incorrect results.
- OCR can misread text; always verify extracted content against the original screenshot.
- Priority is provisional and must be confirmed by an authorised support team.
- Draft responses must be reviewed before sending.
- Never include passwords, MFA codes, API keys, patient data, personal data, or production secrets in test tickets or screenshots.
- Do not perform production changes based solely on this prototype's output.

## 13. Future Enhancements

- Connect to an approved read-only monitoring platform such as PRTG, Zabbix, SolarWinds, or SCOM.
- Integrate with an ITSM platform such as ServiceNow, Jira Service Management, or ManageEngine.
- Externalise and govern the knowledge base with versioning and article ownership.
- Add semantic/vector retrieval and article citations.
- Introduce a CMDB and service-dependency mapping.
- Add role-based access, audit logging, secret redaction, and secure screenshot handling.
- Evaluate a trained classifier or RAG assistant using a reviewed and labelled dataset.
- Add technician approval and feedback capture before any ticket update or response is submitted.

---

**Project type:** Educational prototype  
**Assignment:** 06 — IT / Infrastructure  
**Execution mode:** Local Jupyter Notebook  
**Infrastructure status source:** Simulated  
**Automation boundary:** Triage assistance and draft generation only; human review required
