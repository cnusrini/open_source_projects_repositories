# Open Rx & Dermatology Informatics Suite

**An open-source, modular Python ecosystem for offline drug terminology graphs, dermatopharmacology, clinical NLP, HL7 FHIR interoperability, and formulary auditing.**

[![License](https://shields.io)](LICENSE)
[![Python](https://shields.io)](https://python.org)
[![Open Science](https://shields.io)](#ecosystem-architecture)

---

## Overview

Healthcare and specialty pharmacy software pipelines routinely struggle with fragmented drug terminologies, noisy free-text prescriptions, vehicle-dependent dermatology dosing, and complex HL7 FHIR prior-authorization rules.

This ecosystem breaks the end-to-end medication intelligence pipeline into **five modular, composable open-source Python libraries** (plus a companion **regulatory formulary reconciliation engine**). Every package is designed to run **100% offline on standard CPU hardware** using modern columnar storage (**Apache Arrow & DuckDB**) and **quantized ONNX models**—requiring zero external database servers, zero rate-limited REST APIs, and zero Protected Health Information (PHI).

---

## Ecosystem Architecture

```mermaid
flowchart LR
    RAW["Messy Clinical & Pharmacy Text\n(Drug Names, Sigs, PDFs)"] --> ALIGN["3. rx-embed-align\nContrastive RxNorm Matcher"]
    RAW --> SIG["4. sig-seq2seq\nByT5 Sig Parser + UCUM Safety"]

    NLM["Public NLM / FDA / WHO Data\n(RxNorm, NDC, Orange Book, ATC)"] --> ARROW["1. rx_arrow\nZero-DB Arrow/DuckDB Graph"]

    ARROW --> DERM["2. derm-rx\nTopical Potency (I-VII) & Vehicle Graph"]
    ALIGN --> DERM

    DERM --> FHIR["5. fhir-derm-pa\nHL7 FHIR R4/R5 Bundle & Step-Therapy"]
    SIG --> FHIR

    CMS["CMS drugs.json + Payer PDFs"] --> AUDIT["Companion: formulary-audit\n3-Way Coverage Reconciliation"]
    ARROW -.-> AUDIT
    AUDIT -.-> FHIR

    style ARROW fill:#e8f1fa,stroke:#1f4e78,stroke-width:2px
    style DERM fill:#e8f1fa,stroke:#1f4e78,stroke-width:2px
    style ALIGN fill:#fff3e0,stroke:#d95f02,stroke-width:2px
    style SIG fill:#fff3e0,stroke:#d95f02,stroke-width:2px
    style FHIR fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    style AUDIT fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
```

---

## Repositories Index

| # | Repository | Domain & Core Capability | Technical Stack | Status |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **[`rx_arrow`](https://github.com/cnusrini/rx_arrow.git)** | **Zero-Database Drug Terminology Graph:** Compiles NLM RxNorm, FDA NDC, Orange Book & WHO ATC into Zstd Parquet for `< 0.5 ms` local lookups. | Python, Apache Arrow, DuckDB, Pydantic, Typer | **Active (`v0.1`)** |
| **2** | **[`derm-rx`](https://github.com)** | **Dermatopharmacology & Vehicle Graph:** Classifies topical corticosteroids (Classes I–VII), matches vehicle bioequivalence & checks anatomic site safety. | Python, `rx_arrow`, NetworkX, Pydantic | **In Development** |
| **3** | **[`rx-embed-align`](https://github.com/cnusrini/rx-embed-align.git)** | **Contrastive ML Drug Entity Resolution:** Resolves noisy, abbreviated pharmacy text to canonical RxNorm concepts using ontology hard-negative mining & HNSW search. | PyTorch, Sentence-Transformers, FAISS/HNSW, ONNX | **Active (`v0.1`)** |
| **4** | **[`sig-seq2seq`](https://github.com/cnusrini/sig-seq2seq.git)** | **Neuro-Symbolic `Sig` Parser & Dose Guardrail:** Translates messy prescription shorthand & multi-phase tapers into structured JSON and HL7 FHIR `Dosage` with UCUM safety checks. | PyTorch, `ByT5`, ONNX Runtime, Pint/UCUM, FHIR | **Planned** |
| **5** | **[`fhir-derm-pa`](https://github.com/cnusrini/fhir-derm-pa.git)** | **HL7 FHIR R4/R5 Bundle & Step-Therapy Engine:** Compiles dermatology clinical bundles, validates RxNorm/SNOMED/LOINC/UCUM bindings & evaluates YAML step-therapy policies. | Python, `fhir.resources`, PyYAML, Pydantic | **In Development** |
| **6** | **[`excipio`](https://github.com/cnusrini/excipio.git)** | **Excipient & Contact-Allergen Graph:** Streams FDA DailyMed SPL XML and connects inactive drug ingredients identified by UNII with patch-test allergens to support dermatology and pharmacy safety. | Apache Arrow, SPL XML, UNII | **Initial Repository** |

### Companion Regulatory Audit Repository

* **[`formulary-audit-pdf-vs-machine-readable`](https://github.com/cnusrini/formulary-audit-pdf-vs-machine-readable.git):** Deterministic DuckDB/Arrow reconciliation engine auditing ACA/CMS human-readable formulary PDFs against machine-readable `drugs.json` feeds and prior-authorization policies by RxNorm ID (`v0.4.0`).

---

## End-to-End Integration Example

Each library works standalone via `pip install`, or composes cleanly into a single clinical medication pipeline:

```python
# 1. Resolve messy pharmacy text to canonical RxCUI (rx-embed-align)
# 2. Look up active ingredients & Orange Book AB generics in < 0.5 ms (rx_arrow)
# 3. Verify topical steroid potency class & site safety (derm-rx)
# 4. Parse free-text Sig instructions with UCUM dose validation (sig-seq2seq)
# 5. Compile & validate an HL7 FHIR R4/R5 prior-authorization bundle (fhir-derm-pa)
```

---

## Engineering & Open-Science Standards

All repositories in this suite adhere to uniform software engineering and reproducibility practices:

* **100% Public & Synthetic Fixtures:** Every repository ships with synthetic or public NLM/FDA/CMS sample datasets so unit tests and benchmarks run offline in `< 5 seconds` without Protected Health Information (PHI).
* **Permissive Open-Source Licensing:** Released under **Apache License 2.0** (`SPDX-License-Identifier: Apache-2.0`) with CC BY 4.0 documentation/data assets.
* **Automated Multi-OS CI & Strict Typing:** Enforces `mypy --strict`, `ruff` linting/formatting, and `>= 90–95%` `pytest` coverage across Linux, macOS, and Windows.
* **Hosted Documentation:** Live MkDocs Material documentation sites with reproducible tutorials and API references.

---

## Contributing & Collaboration

Contributions, bug reports, benchmark datasets, and clinical informatics feedback are welcome across all repositories!

* Browse **`good first issue`** tickets in any of the linked repositories above.
* Open an issue in this index repository for cross-project integration ideas or research collaborations.

**Maintainer:** Srinivas Babu Ratnam • [GitHub (@cnusrini)](https://github.com)
