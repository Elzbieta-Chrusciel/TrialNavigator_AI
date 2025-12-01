# TrialNavigator AI: A Proof-of-Concept Multi-Agent System for Trial Discovery and Eligibility Screening

## Project Overview: A Patient-Centered Approach for Trial Matching

This project is a **proof-of-concept** developed primarily to explore the power and of **Multi-Agent Systems** and **LLM reasoning**. The goal is not to replace advanced commercial systems, but to demonstrate a **novel, accessible solution** that could support individual clinicians or empower patients in their search for therapies.

**The Problem:** Clinical trial recruitment remains a major challenge; up to **80% of trials fail to meet enrollment targets or timelines**, creating a significant bottleneck that leads to therapy delays and substantial losses for sponsors. For patients, this often means missing out on potentially life-saving treatment access. This high failure rate stems partly from the time-consuming process of patient matching. The core technical challenge is extracting and matching eligibility criteria from **complex, unstructured, narrative patient data** (such as clinical notes and imaging results), an issue perfectly suited for an AI-agent solution.

**The Focus (Domain Expertise):** I chose to focus on **lung cancer** because of my previous experience in **immuno-oncology research** specifically in this area. This background provided the necessary domain knowledge to design the system's logic around critical biomarkers and treatment pathways, ensuring the proof-of-concept is clinically relevant.

**The Solution (Demonstrated Skills):** This system provides a transparent method to automate that comparison. It tackles the technical challenge posed by the **unstructured, narrative nature** of clinical trial criteria. By using **LLM-based agents** for **natural-language reasoning** and **tool integration**, the system offers a consistent, verifiable approach to eligibility screening.

***

## Key Features & Technical Skills

| Component | Skill Demonstrated |
| :--- | :--- |
| **Multi-Agent Workflow** | Design and orchestration of two distinct, sequential LLM agents (Trial Discovery $\to$ Matching). |
| **Tool Integration** | Seamless use of external API (ClinicalTrials.gov) and Google Search Tool. |
| **Structured Reasoning** | LLM output constrained to structured JSON (e.g., Match Score, Eligibility, Confidence). |
| **State Management** | Implementation of a **Patient Memory** module to track longitudinal screening history. |
| **Clinical Logic** | Application of strict exclusion logic and criteria comparison. |

***

## Architecture and Agent Workflow

The system uses a sequential **Two-Agent Model** managed by a custom Python orchestration function, ensuring clear separation of roles and reliable flow.

### Agent 1: The Discovery & Retrieval Agent
**Role:** Finding relevant clinical trials.

| Step | Action | Tools Used | Key Outcome |
| :--- | :--- | :--- | :--- |
| **1. Trial ID Discovery** | Generates tailored queries based on patient's details (e.g. type and stage of cancer and biomarkers) to find relevant clinical trials on the web. | `Google Search Tool` | Identifies initial list of **NCT Numbers** (Trial IDs). |
| **2. Trial ID Fallback** | If the initial search yields too few results, a **list of selected NCT Numbers** is added to the list of candidates. | Local Data Source (Hardcoded IDs) | Ensures a minimum set of IDs are available for matching and serves as an **element of Agent Quality Evaluation**. |
| **3. Criteria Retrieval** | Uses the combined list of NCT Numbers (from search and fallback) to fetch the full, detailed eliglibility criteria. | `ClinicalTrials.gov API` | Retrieves the trial **inclusion/exclusion criteria** required for matching. |

---

### 2. Agent 2: The Eligibility Screening Agent
**Role:** Performing the clinical reasoning and comparison.


| Step | Action | Tools Used | Key Outcome |
| :--- | :--- | :--- | :--- |
| **1. Data Preparation** | Receives the inputs and formats the patient and trial data into the structured prompt for the initial scoring LLM call. | *(None)* | Creates the input for the core matching task. |
| **2. Core Matching and Scoring** | Performs the **first LLM call** to compare the patient profile against criteria, generating the structured eligibility score and assessment (JSON). | *(None - Core LLM/Agent Reasoning)* | Determines a quantitative match score and binary eligibility status. |
| **3. Explanation Synthesis** | Performs a **second LLM call** using the patient's raw profile text and the structured match assessment to generate a clinical narrative. | *(None - Core LLM/Agent Reasoning)* | Generates a professional, easy-to-read explanation for the final eligibility decision. |
| **4. Decision and Output** | Combines the full structured assessment (match score, eligibility decision and key factors) and narrative explanation to provide the final result for each trial. | *(None)* | Provides complete output for the user, summarizing the top match, overall eligibility, and key justifications. |


***

## Demonstration and Evaluation

The end-to-end workflow is tested using **four realistic lung cancer patient profiles** to demonstrate consistency and accuracy across diverse clinical scenarios. **To enable evaluation and verify the core matching resoning against a known outcome**, the system utilizes a **curated list of five actively recruiting lung cancer trials**. This list serves as a reliable ground truth baseline, as each of the evaluation patients is designed to be a clear match for one or two specific trials from this set.

| Trial ID | Trial Title/Description | Relevance to Evaluation |
| :--- | :--- | :--- |
| **NCT04995523** | ARTEMIDE-01 | Matches Patient 1 (Post-immunotherapy progression) |
| **NCT06928389** | Ivonescimab Study | Matches Patient 1 (Post platinum/PD-1) |
| **NCT03786692** | Carbo/Pem/Bev±Atezo | Matches Patient 2 (EGFR+, Chemo-naive) |
| **NCT05254184** | KRAS Vaccine Trial | Matches Patient 3 (KRAS-mutated, Treatment-naïve) |
| **NCT05845671** | Amivantamab Study | Negative control (Used for exclusion testing) |

The table below summarizes the expected outcomes for the four evaluation patients:

| Patient Profile | Status | **Matched Trial IDs (For Verification)** | Key Features |
| :--- | :--- | :--- | :--- |
| **Patient 1 (Martinez)** | Eligible | **NCT04995523, NCT06928389** | Post-immunotherapy progression |
| **Patient 2 (Chen)** | Eligible | **NCT03786692** | EGFR-mutated, chemo-naive |
| **Patient 3 (Anderson)** | Eligible | **NCT05254184** | KRAS-mutated, treatment-naïve |
| **Patient 4 (Kowalski)** | Not Eligible | N/A | **Negative Control** (Multiple exclusions met) |

The evaluation confirms the system's ability to consistently provide high match scores for eligible patients and apply strict exclusion rules for negative controls, generating short, justifiable clinical explanations for every decision. Full numerical match scores and the detailed JSON output for each patient are available in the accompanying notebook.

***

## Technology Stack

| Category | Component | Purpose |
| :--- | :--- | :--- |
| **LLM Engine** | **Gemini 2.0 Flash** | Core reasoning, content extraction, and structured output generation. |
| **Tools/APIs** | `Google Search`, `ClinicalTrials.gov` | Real-time data access and verification. |
| **Python** | `google-genai`, `requests`, `logging`, `dataclasses` | Agent definition, API communication, observability, and data structuring. |

***

## Future Work and Potential Extensions

* **Prioritized and Weighted Match Scoring:** Developing an algorithm that assigns numerical **weights** to criteria based on clinical importance (e.g., scoring biomarker match higher than general criteria).
* **Enhanced Explainability:** Implementing **Structured Reasoning Steps** and providing direct **Citations** (outputting the exact criteria sentence) to justify every decision.
* **Better Structured Data Extraction:** Implementing more rigorous **Semantic Parsing** to convert complex narrative trial criteria into standardized, machine-readable rules (e.g., JSON).

***

## Setup and Execution

* **Dependencies:** Ensure you have the required Python libraries installed (`google-genai`, `requests`, etc.).
* **API Key:** Set up your Gemini API key as an environment variable (`GEMINI_API_KEY`).
* **Execution:** Run the cells sequentially within the `Clinical_Trial_Eligibility_Screening_Two_Agents.ipynb` file. The final cells execute the full workflow across the four demo patients.