# Usage Guide

This guide explains how to use the Legal Workflow Distiller prompt safely and consistently.

## Intended Users

This prompt is intended for:

- legal operations teams building reusable AI workflows;
- in-house legal teams standardizing repeated review tasks;
- lawyers or legal engineers converting repeated work into checklists, templates, skills, agents, or automations;
- compliance teams auditing whether recurring work is suitable for process improvement.

It is not intended for non-lawyers to bypass legal review.

## Before You Start

Confirm that you are authorized to inspect the workspace or materials you plan to analyze. Remove or isolate any materials that should not be processed by an AI assistant, including:

- personal information;
- customer or merchant records;
- privileged legal communications;
- litigation strategy;
- internal investigation materials;
- confidential contracts;
- API keys, tokens, credentials, or logs with secrets;
- non-public business or product strategy.

## Recommended Workflow

1. Create a working copy of the relevant workspace if needed.
2. Remove materials that should not be included in the audit.
3. Open `prompts/legal-workflow-distiller-v1.0.0.md`.
4. Paste the prompt into your AI workspace.
5. Keep the run in read-only audit mode for the first pass.
6. Ask the AI to identify accessible materials, evidence limits, and existing assets before making recommendations.
7. Review the candidate workflow list manually.
8. Create or update workflow assets only after human approval.

## Expected Inputs

The prompt works best when the workspace contains at least some of the following:

- previous legal review outputs;
- contracts or agreement review notes;
- compliance reports;
- risk registers;
- legal research memos;
- evidence indexes;
- policy or platform governance documents;
- product requirement documents;
- spreadsheets or trackers;
- existing skills, agents, templates, checklists, or automations.

The prompt can still be useful with limited history, but the output should be treated as lower confidence.

## Expected Outputs

A good output should include:

- accessible material scope;
- evidence limitations;
- existing asset coverage matrix;
- candidate reusable legal workflows;
- scoring across reuse value, stability, risk control value, feasibility, and asset gap;
- recommended asset type;
- high-priority creation or extension proposals;
- skipped items and reasons;
- human legal review checkpoints.

## Quality Checklist

Before accepting an output, check whether it:

- cites the actual files, dates, headings, tables, or records used as evidence;
- separates confirmed facts from assumptions;
- marks uncertain material as pending confirmation;
- avoids including client, matter, dispute, contract, personal, or confidential details;
- recommends the smallest useful asset type;
- explains why low-confidence candidates should not be created yet;
- includes human legal review points;
- flags external law, regulation, case law, and platform-rule updates for verification.

## When Not To Use It

Do not use this prompt to:

- generate final legal advice;
- automate litigation strategy;
- process materials you are not authorized to inspect;
- publish confidential or privileged information;
- make legal decisions without lawyer review;
- convert highly individualized matter strategy into generic playbooks;
- create a broad "universal legal assistant" with unclear boundaries.

## Versioning

Prompt versions are tracked in the filename and `CHANGELOG.md`. When modifying a prompt, prefer creating a new version if the behavior, output format, or safety model changes materially.
