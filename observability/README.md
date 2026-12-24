## Introduction

ONIX provides OTEL based telemetry. In particular, the observability platform in ION collects audit logs of messages exchanged on the ION network. This data is sent from both sender and receiver ONIX. Refer to https://github.com/beckn/beckn-onix/blob/main/pkg/plugin/implementation/otelsetup/OBSERVABILITY.md for details. In order to prevent Personally Identifiable Information (PII) from being sent to observability, ONIX allows a configuration file (audit-fields.yaml) that can specify which fields to be masked and how. This folder contains such a configuration file. ONIX installations should set their `plugins.otelsetup.config.auditFieldsConfig` to the value `https://raw.githubusercontent.com/indonesiaopennetwork/ion-onix/refs/heads/main/observability/audit-fields.yaml`. That will point to the file in this folder. 

## Contents of this folder

This folder contains the following artefacts:
1. ION_Strict_PII_Exclusion_Register.csv - This file is provided by ION Product Team (and vetted by ION Legal team). This file contains the fields that need to be masked before the audit log is sent to observability.
2. ION-PII-Attribute-Registry.csv - This registry records one row per attribute path from the Business/Legal register or the Release2 candidate scan, with applicable endpoints. `Enforced through` names the effective key, suffix, or exact path override in `audit-fields.yaml`. `Mask type` describes what ONIX emits. The external tracking-feed exclusion is recorded separately from the payload paths.
3. audit-fields.yaml - This is the configuration file that will ensure that PII identified in the file above are not transmitted to Observability.

## Tips for authoring audit-fields.yaml
- Where just the attribute name itself identifies PII target (e.g. fullName, phoneNumber, email, alternatePhoneNumber), use it without having to disambiguate.
- When the attribute name itself is ambiguous (e.g. in participants[].descriptor.name, the attribute name of `name` in this context could be a person's name. However in other places it could be a product name or something else), provide a suffix path rather than a name. (e.g. `participants.descriptor.name` in the example case). 
- Observability does not need data that is remotely PII. So err on the side of unwanted redaction rather than missing a PII 

## Latest audit masking update

| Applied date | Business/Legal source applied | Supplemental source | Scope |
| --- | --- | --- | --- |
| 2026-12-24 | [`ION_Strict_PII_Exclusion_Register.csv`](ION_Strict_PII_Exclusion_Register.csv), 2026-12-24 snapshot, 273 rows. SHA-256 `2d08ae690ff90eb609461813bb26a9cfff4c52a30e53b63c10f94d3d59443bc7` | ION Release2 at `2d37d89ae8b583546b57a2b3174bd574f6ba371a`, 929 candidate paths from core, Common, Trade, and Logistics schemas. Candidate CSV SHA-256 `b91e41df70629dd96db9f1c5b283f1aeede601776afd14d76e154a9fbfef1cc8` | 948 distinct JSON payload paths after combining both sources. The Business/Legal entry for coordinates in the external tracking feed applies outside ONIX payload masking. |

Compare the latest Business/Legal CSV's SHA-256 with the value in this row. A different checksum identifies a revision awaiting reconciliation. Replace this row when the new revision is propagated to `audit-fields.yaml` and the attribute registry.

### Masking decisions

- Release2 candidates are masked as a precaution. This includes context-dependent fields such as postal codes, participant identifiers, document references, and free text. Where a strict exclusion covers an entire object or collection, a path override replaces that value, including undeclared members. Release2 callback and tracking paths have their own rows alongside the original Business/Legal expressions.
- The following pre-existing keys remain as precautionary coverage for alternate names and payload variants outside the current registry: `accountHolderName`, `alternatePhone`, `displayName`, `emailAddress`, `fullName`, `mobile`, `paidAt`, `paymentURL`, `providerEmail`, `providerPhone`, `supportEmail`, `supportPhone`, `txnRef`, and `vpa`.
- Verified with synthetic payloads against `beckn-onix` revision `4209b76549346cd86706898e026897f68f44483f`. The configured adapter image uses a floating tag, so this records the runtime revision tested locally.


