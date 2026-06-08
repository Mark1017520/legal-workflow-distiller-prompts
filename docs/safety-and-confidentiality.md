# Safety and Confidentiality

Legal workflow prompts can be useful only if they preserve confidentiality, privilege, and professional judgment. Use this project conservatively.

## Baseline Rule

Reusable assets should contain methods, structures, review dimensions, output formats, quality checks, and human review points. They should not contain real client facts, matter strategy, confidential documents, personal data, or non-public business information.

## Sensitivity Levels

| Level | Description | Handling |
| --- | --- | --- |
| S0 | Generic methods, public rules, abstract workflows, public documentation, non-sensitive templates | Usually suitable for reusable assets |
| S1 | Internal but non-sensitive process knowledge or sanitized work patterns | May be reused after review and sanitization |
| S2 | Client names, contract content, matter facts, evidence files, internal records, business data | Use only as clues for identifying patterns; do not copy into reusable assets |
| S3 | Personal data, trade secrets, litigation strategy, privileged communications, internal investigations, credentials, sensitive logs | Do not include in reusable assets or public repositories |

## Public Repository Rules

Before publishing any prompt, example, output, or documentation:

- remove real names, emails, phone numbers, IDs, addresses, account identifiers, and user handles;
- remove customer, merchant, vendor, counterparty, employee, or regulator names unless they are intentionally public and relevant;
- remove contract text that is not public or licensed for reuse;
- remove case facts, dispute timelines, investigation findings, and legal strategy;
- remove screenshots, logs, exports, spreadsheets, and evidence bundles unless fully sanitized;
- scan for API keys, tokens, credentials, private keys, and local filesystem paths;
- include a disclaimer that outputs are not legal advice and require human review.

## AI Workspace Rules

When running the prompt in an AI workspace:

- use local or approved environments for sensitive work;
- keep the first run read-only;
- ask the assistant to report what it can and cannot access;
- require source citations for material claims;
- require explicit uncertainty labels;
- stop if the assistant attempts to create or modify files before approval;
- review all candidate assets before creation.

## Human Review Points

Human legal review is required when:

- a workflow affects legal rights, obligations, liability, regulatory exposure, enforcement, or dispute strategy;
- the output references current laws, regulations, cases, agency guidance, or platform rules;
- confidential, privileged, or personal information may be involved;
- the asset could be reused by non-lawyers;
- the workflow may create over-automation or unauthorized practice risk.

## Pre-Publication Checklist

- No real client, counterparty, user, employee, merchant, vendor, or case names.
- No confidential contract clauses or non-public negotiations.
- No personal information.
- No privileged communications.
- No litigation or investigation strategy.
- No non-public product, security, financial, or operational data.
- No secrets, tokens, credentials, private keys, or local paths.
- No examples that can be traced back to a real matter.
- License and disclaimer are present.
- A qualified reviewer has checked the material before release.
