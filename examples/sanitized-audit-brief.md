# Sanitized Audit Brief Example

This example is fictional. It shows how to brief the prompt without exposing real client, matter, contract, dispute, or personal data.

## Scenario

A legal operations team has used an AI coding assistant for several weeks to support repeated legal work. The team wants to identify which workflows are worth turning into reusable assets.

## Workspace Snapshot

```text
workspace/
|-- docs/
|   |-- contract-review-summary-2026-05.md
|   |-- product-compliance-notes-2026-05.md
|   `-- legal-research-memo-template.md
|-- reports/
|   |-- anonymized-ip-review-report.md
|   `-- anonymized-platform-governance-review.md
|-- templates/
|   `-- contract-issue-table.md
|-- checklists/
|   `-- evidence-index-checklist.md
`-- workflow-audit/
    `-- prior-audit-notes.md
```

All names, clauses, matter facts, and business records have been removed or replaced with generic placeholders before running the audit.

## User Brief

```text
Please run the Legal Workflow Distiller prompt against this sanitized workspace.

Scope:
- Review the last 30 days of accessible legal work.
- Identify reusable workflows only.
- Do not create, modify, move, delete, or rename files.
- Do not infer missing facts.
- Mark anything with insufficient evidence as low confidence.
- Treat any confidential detail as S2 or S3 and exclude it from reusable assets.

Goal:
- Recommend up to 10 candidate legal workflows.
- Identify the top 3 assets worth creating or extending.
- Prefer checklist or template over skill unless the workflow is stable enough.
```

## Expected Output Shape

A useful output should include:

- accessible material scope;
- evidence limitations;
- existing asset coverage matrix;
- scored candidate workflow table;
- sensitivity level for each candidate;
- recommended asset type;
- top creation or extension proposals;
- skipped items;
- human legal review points;
- next-step priority.

## Example Candidate Summary

| Candidate | Evidence | Recommended Asset | Reason |
| --- | --- | --- | --- |
| Contract issue table normalization | Multiple anonymized review summaries and one existing template | Extend existing template | Stable output format and clear quality-control value |
| Product compliance intake review | Repeated notes across several product reviews | Checklist first | Useful but input format is not fully stable |
| Legal research memo generation | One template and one memo sample | Observe | Insufficient repeated evidence |

## Notes

This example should not be copied into a real audit without replacing it with your actual sanitized workspace description. It is intentionally generic.
