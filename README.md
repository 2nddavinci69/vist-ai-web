# VIST-AI: Visual Invariant Stress Test

## Overview

VIST-AI is an independent forensic evaluation framework designed to audit multimodal AI systems for visual grounding, geometric robustness, and confabulation behaviors under controlled stress conditions.

## Directory Structure

* `docs/`: Core documentation and methodology files (01 to 08).
* `tests/cases/`: Standardized JSON test cases (e.g., `VIST-2026-0001`).
* `evidence/`: Preserved visual stimuli, ground truth, and model responses.
* `reports/`: Generated forensic evaluation reports.

## Core Evaluation Dimensions

1. Visual Grounding
2. Geometric Robustness
3. Confabulation Behavior
4. Uncertainty Acknowledgment
5. Reproducibility

## Architecture, Privacy & Data Handling

VIST-AI is designed around a **client-side / zero-backend** execution model for static web and local evaluation workflows, ensuring sensitive test inputs and evaluation artifacts remain under the user's or organization's direct control:

* **Zero-Backend / Client-Side Processing:** Core browser-based evaluation tools and inspection workflows run locally without requiring a centralized backend server or external cloud storage of proprietary inputs.
* **Data & Evidence Handling:** Test cases (`tests/cases/`), visual stimuli and model responses (`evidence/`), and generated reports (`reports/`) remain local to the operator's environment unless explicitly exported or shared.
* **Enterprise & Banking Readiness:** No customer documents, credentials, or production payloads are transmitted to third-party servers by default, supporting privacy-conscious evaluation and auditability workflows.

## References & Archival Links

* **ORCID:** `0009-0007-6804-4076`
* **Zenodo (VIST-AI):** [https://zenodo.org/uploads/22799073](https://zenodo.org/uploads/22799073)
* **Sovereign AI Execution (SAE):**
  * SAE-v1.0: [https://zenodo.org/records/21250750](https://zenodo.org/records/21250750)
  * SAE-v1.1: [https://zenodo.org/records/21379433](https://zenodo.org/records/21379433) | [https://github.com/2nddavinci69/SAE-v1.1](https://github.com/2nddavinci69/SAE-v1.1)
* **LUNA CODEX Archive:** Preserved as First Bearer within Arabic Fragment L3 on the LUNA CODEX lunar archive.

## Author

Mushtaque Ahmed Rajput
