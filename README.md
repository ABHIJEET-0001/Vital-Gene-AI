# 🧬 VitalGene AI
Precision pharmacogenomics clinical decision support — turning genomic variants into actionable, evidence-based guidance.

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/ABHIJEET-0001/Vital-_Gene)
[![React](https://img.shields.io/badge/React-18.3-61DAFB.svg)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.2-646CFF.svg)](https://vitejs.dev/)
[![GenAI](https://img.shields.io/badge/Google--Gemini--Pro-orange.svg)](https://deepmind.google/technologies/gemini/)
[![CPIC](https://img.shields.io/badge/Clinical-CPIC%20Aligned-2ecc71.svg)](https://cpicpgx.org/)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)](LICENSE)

---

## Overview

VitalGene AI is a clinical-grade pharmacogenomics (PGx) analyzer that converts patient VCF data into concise, evidence-backed clinical recommendations. The system identifies pharmacogenomic variants, maps diplotypes and predicted phenotypes, and produces CPIC-aligned guidance plus a human-readable clinical rationale generated with a generative AI assistant.

Purpose:
- Reduce adverse drug reactions and optimize dosing using genomic intelligence.
- Provide clinicians with clear, evidence-based explanations and EHR-ready outputs.

---

## Key Features

- High-fidelity VCF parsing (VCF v4.2 compatible; client-side processing)
- Automated rsID extraction and PharmGKB/ClinVar cross-referencing
- CPIC-aligned phenotype/dosing recommendations (Level A evidence where available)
- Generative clinical rationale (human-readable explanations via Google Gemini Pro)
- Interactive clinician dashboard with patient and population views
- EHR-ready export formats (structured JSON compatible with HL7 FHIR patterns)
- Privacy-first design: in-memory processing and anonymization of identifiers

---

## Supported Genes & Medication Classes

The project currently prioritizes genes with Level A CPIC guidance or high clinical relevance:

| Gene | Medication Class | Example Medications |
| :--- | :--- | :--- |
| CYP2D6 | Opioids / Pain | Codeine, Tramadol |
| CYP2C9 | Anticoagulants | Warfarin |
| CYP2C19 | Antiplatelets | Clopidogrel |
| SLCO1B1 | Statins | Simvastatin |
| TPMT | Immunosuppressants | Azathioprine |
| DPYD | Chemotherapy | Fluorouracil (5-FU) |

(Expand the gene list as validation and evidence curation proceeds.)

---

## Technical Architecture

VitalGene AI runs a synchronous, privacy-preserving pipeline:

```mermaid
graph TD
    A[Patient VCF File] -->|Upload| B(VCF Parser)
    B -->|Extract rsIDs & variants| C{Genomic Engine}
    C -->|Gene-specific modules| D[Phenotype & Diplotype Inference]
    D -->|Map to CPIC| E[Risk & Recommendation Matrix]
    E -->|Trigger| F[Gemini Pro AI]
    F -->|Synthesize rationale| G[Final Diagnostic Report]
    G -->|Interactive UI| H[Clinician Dashboard]
    G -->|Export JSON| I[HL7 FHIR-friendly payload]
