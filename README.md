# External API Security Framework

Working repository for the external API security control framework, the pattern catalogue and the HKMA/ARTEX response.

**Status:** v1.3, 17 December 2026  |  **Classification:** Internal  |  **Owner:** Cyber Security Architecture

## The argument in one paragraph

The HKMA circular of 2 June 2026 asks authorised institutions to test whether their existing controls remain sufficient if the scale and speed of attack accelerate. It does not prescribe a new control standard. The answer is therefore not another standards mapping; it is evidence that controls are calibrated for machine-speed, credential-led attack on the periphery of the estate, where broker portals, employee mobile backends and UAT environments sit. This repository contains that argument, the 82 controls that support it, and the 22 patterns that turn the controls into configuration, tests and success thresholds.

## What is inside

| Path | What it is | Use it for |
|---|---|---|
| `FRAMEWORK.md` | The complete document: argument, methodology, control framework, pattern catalogue, regulatory mapping, operating plan, register appendix and references | Reading end to end, printing, or pasting into a corporate workspace |
| `methodology.md` | Source selection, evidence grading, derivation logic, standards conflicts, limitations and maintenance | Defending the method in a review |
| `patterns/` | 22 pattern cards, one file each, with anti-pattern, real-world case, target configuration, test, success criteria and a verification block (external scan, ARTEX-class red team, other evidence) | Lifting a single pattern into a design review or control assessment |
| `patterns/MFA-api-access.md` | MFA-for-API crosswalk: 14 anti-patterns mapped to cards, five claims C1 to C5, wrong-pattern/right-pattern table | Checking that a card covers the MFA failure you have in mind |
| `register/controls.csv` | The 82 controls with every field: statement, standards mapping, guidance, evidence, test, owner, frequency and KRI | Filtering, sorting, importing into a GRC tool |
| `register/External_API_Security_Control_Matrix.xlsx` | The same register with assessment columns (current state, gap, target date, notes), data validation and charts | Running the current-state assessment with control owners |
| `register/field-definitions.md` | Definitions for every column in the CSV | Avoiding ambiguity when the register is populated |
| `checklists/API-Triage-Checklist.md` | Ten checks, red/amber/green, about 30 minutes per API, written as an overlay on existing internal standards | Triaging the estate before the full assessment |
| `checklists/api-triage-template.csv` | Empty template, one row per API | Recording triage results |
| `governance/operating-model.md` | Decision rights, proposed domain owners and the application manifest schema | Answering who decides what; manifests are pending the tooling goal |
| `cots/vendor-assurance-checklist.md` | Deployment, integration and attestation checks for commercial software | Assessing COTS and SaaS |
| `regulator/regulator-summary.md` | Two-page supervisory summary, completion-ready | Preparing for an HKMA conversation |
| `sources/references.md` | 49 numbered sources with publisher, date, URL and what each supports | Checking a citation or building a reading list |
| `sources/source-notes.md` | Working notes on the key sources and what was verified | Auditing the evidence behind a claim |
| `diagrams/` | Figure 1 as Mermaid source and PNG | Editing or reusing the architecture diagram |

## Start here

1. Read `FRAMEWORK.md` sections 1 to 5 for the argument and scope.
2. Read section 6 for the method, then section 7 for the controls.
3. Read section 8 for the pattern catalogue, which is the part written for daily use.
4. Use `register/controls.csv` or the workbook to assess the estate against the controls.

## How the pieces relate

The derivation runs in one direction: threat behaviour, then failure mode, then control, then test, then evidence. The 22 patterns are the failure modes. The 82 controls are the requirements that prevent them. The workbook is where the institution records whether each control operates. The references are the evidence layer that lets a reviewer trace a claim back to a primary source.

## Numbers

- 12 control domains, 82 controls: 50 Baseline, 25 Intermediate, 7 Advanced.
- 22 patterns, each mapped to three to seven controls.
- 49 sources, graded A (regulatory text, official guidance, standards or RFCs), B (first-party reporting: incident reporting, vendor research and vendor documentation) or C (secondary analysis).

## Citing

Every inline marker of the form [R#] resolves in `sources/references.md`. Standards are cited by document and clause, not by a generic URL. Paywalled standards are cited by document and clause; the link is the publisher's page.

## Classification and handling

Internal. The repository contains no customer data and no non-public bank information; every source is public. It should remain private and should not be transferred to a public repository or an external AI service without a handling decision. The framework is a design reference, not a compliance attestation, and it does not replace the institution's C-RAF 2.0 assessment or a supervisory submission.

## Maintenance

`FRAMEWORK.md`, the pattern cards and the references are generated from the register and the pattern data. Edit the sources and regenerate rather than editing the generated files; otherwise the next rebuild will overwrite the change. The review cycle is quarterly, and after any material change to HKMA guidance or the external attack surface.
