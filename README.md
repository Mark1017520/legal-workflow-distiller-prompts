# Legal Workflow Distiller Prompts

Reusable prompts for auditing recent legal work and distilling repeatable AI-assisted legal workflows into skills, agents, automations, templates, checklists, or improvements to existing workflow assets.

The current core prompt is written in Chinese and designed for a Codex-style local workspace. It runs in a read-only audit mode by default and focuses on reusable workflow patterns, not on replacing legal judgment.

## What This Project Does

This repository helps legal, compliance, and legal-operations teams:

- review recent AI-assisted legal work for repeatable patterns;
- identify which workflows are worth turning into reusable assets;
- choose the smallest useful asset type, such as a checklist before a full skill;
- preserve quality through source citation, sensitivity grading, and human review checkpoints;
- avoid hard-coding confidential case facts, customer details, or privileged legal strategy into reusable prompts.

## Repository Structure

```text
.
|-- prompts/
|   `-- legal-workflow-distiller-v1.0.0.md
|-- docs/
|   |-- safety-and-confidentiality.md
|   `-- usage.md
|-- examples/
|   `-- sanitized-audit-brief.md
|-- CHANGELOG.md
|-- CONTRIBUTING.md
|-- LICENSE
`-- README.md
```

## Quick Start

1. Open `prompts/legal-workflow-distiller-v1.0.0.md`.
2. Copy the prompt into a local AI coding or document-analysis workspace.
3. Run it against a workspace that you are authorized to inspect.
4. Keep the first pass in read-only audit mode.
5. Review the output manually before creating any reusable legal workflow asset.

For a fuller walkthrough, see `docs/usage.md`.

## Core Prompt

- `prompts/legal-workflow-distiller-v1.0.0.md`: a read-only audit prompt for identifying reusable legal workflow assets from a Codex workspace.

## Versioning

The public prompt version is `v1.0.0`. Repository releases should use the same version line unless the project later contains multiple independent prompts.

## Example

See `examples/sanitized-audit-brief.md` for a fictional, sanitized scenario that shows how to brief the prompt without exposing real client, matter, contract, dispute, or personal data.

## Safety Model

This project uses a conservative sensitivity model:

- `S0`: generic methods and public information that can usually be reused;
- `S1`: internal but non-sensitive methods that may be reused after sanitization;
- `S2`: confidential context that can only be used as a clue, not copied into reusable assets;
- `S3`: highly sensitive material that must not be included in reusable assets.

See `docs/safety-and-confidentiality.md` before using this prompt with real legal materials.

## Not Legal Advice

This project is a prompt library, not legal advice. Outputs generated from these prompts should be reviewed by a qualified legal professional before being used for legal, compliance, regulatory, litigation, contract, privacy, intellectual property, employment, corporate, or product decisions.

Do not upload confidential materials, personal information, customer data, trade secrets, litigation strategy, privileged information, internal investigation materials, API keys, account credentials, or non-public business records to any public repository.

## Contributing

Contributions are welcome if they improve clarity, safety, portability, examples, or prompt quality. Do not submit real client materials, matter facts, contract text, dispute records, privileged information, personal data, or confidential business information.

See `CONTRIBUTING.md`.

## License

MIT License. See `LICENSE`.
