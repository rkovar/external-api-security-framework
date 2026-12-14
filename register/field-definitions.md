# Control register: field definitions

The CSV has one row per control and the columns below. The workbook carries the same fields plus the assessment columns (current state, gap, target date, notes).

| Column | Definition |
|---|---|
| `id` | Control identifier, `API-DD.N`. Stable across versions; do not renumber when a control is retired. |
| `domain` | Domain code, `API-01` to `API-12`. |
| `domain_name` | Domain title. |
| `title` | Short control name, used in the report tables. |
| `statement` | The requirement. Written so that it can be tested, not so that it can be agreed. |
| `type` | Prevent, Detect or Respond. |
| `threat` | The failure the control addresses, in plain language. |
| `owasp` | OWASP API Security Top 10 (2023) mapping. |
| `asvs` | OWASP ASVS 5.0 chapter mapping. |
| `nist228` | NIST SP 800-228 recommendation mapping (REC-API-n). |
| `nist53` | NIST SP 800-53r5 control family or control mapping. |
| `cis` | CIS Controls v8.1 safeguard mapping. |
| `cis_api` | CIS API Security Guide lifecycle stage or section. |
| `pci` | PCI DSS 4.0.1 requirement, where cardholder data is in scope. |
| `iso` | ISO/IEC 27001:2022 Annex A control. |
| `hkma` | HKMA anchor: C-RAF domain, TM-C-1, PCICSO Code section or AI guidance. |
| `maturity` | Baseline, Intermediate or Advanced. Baseline is required for every external API. |
| `guidance` | How to implement the control, including the common failure mode. |
| `evidence` | The artefact a reviewer should be able to see. |
| `test` | The procedure that proves the control operates. |
| `owner` | Accountable role, not a committee. |
| `frequency` | How often the control is operated or tested. |
| `kri` | The indicator that shows whether the control is working. |

## Assessment columns (workbook only)

| Column | Definition |
|---|---|
| `Current state` | Implemented, Partial, None or Not assessed. |
| `Gap` | Calculated from the current state: None, Partial or Full. |
| `Target date` | Date by which the gap closes. |
| `Notes` | Free text: exception reference, compensating control, evidence location. |
