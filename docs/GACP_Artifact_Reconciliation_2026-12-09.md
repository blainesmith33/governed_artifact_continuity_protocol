# GACP artifact reconciliation — 2026-12-09

## Scope and status

Owner authorized preservation and restoration following the conversation-to-repository reconciliation. Baseline main: 2dab82ad270136bb0cd27e171c03fc574451d60f. This record documents findings, not new implementation authorization.

Six extracted conversations (Markdown and raw JSON), earlier ChatGPT/Codex archives, current governance and templates, and all 45 listed branch inventories were examined through targeted searches and comparisons. This is not certification of exhaustive semantic review, all historical commits, or all external attachments. Branch-only cross-project handoffs remain preserved in their respective branches and are not automatically candidates for main.

## Historical recovery

- **Restored:** `handoffs/codex/2026-08-07/GACP_Operational_Kit_Merge_With_Reporting_Governance_Result_2026-08-07.json`. Source commit f41f387fc7bfad45d9605279e0b74ea0fe325404; restoration commit 249b48b28d9242bb5d9cfe37686d7d403764c035; original and restored blob SHA 82ee6372256bafc2c1687fb4de4266287ee87ade match.
- **Recovery exception:** GACP_File_First_Governed_Handoff_Manifest.json, version 0.1, handoff ID gacp-file-first-workflow-2026-08-03-draft-01, dated 2026-08-03, ChatGPT Work, pending-owner-review, approval_reference null. Partial metadata survives in Governed Artifact Continuity Protocol raw export, mapping node 6232c7da-42d6-5b48-9b89-34a537a775d4. Full original unavailable.
- **Recovery exception:** GACP_File_First_Governed_Handoff_Manifest(1).json, version 0.1, handoff ID gacp-file-first-workflow-2026-08-03-approved-01. Attachment metadata survives in GACP handoff verification, Governed Artifact Continuity Protocol, and Workflow Approval Process raw exports. Identifier alone does not establish approval. Full original unavailable.
- Owner completed a local filename search under /home/deck and /run/media/deck; three copies of the current operation manifest template were found, not the historical manifests. Library searches did not recover the original draft. Do not fabricate missing bytes. The version 1.0 operation manifest template is a functional successor, not an exact historical replacement.
- GACP_File_First_Governed_Handoff_Workflow(1).md: overlapping attachment content; canonical root workflow exists; exact equivalence unverified. Do not introduce competing authority.
- GACP_Codex_Sandbox_Host_Remediation_Authorization_2026-08-07.md: historical alternate draft found in raw tool-call content; current GACP_Sandbox_Remediation_Authorization_2026-08-07.md covers the same authorization. Preserve current canonical record; do not duplicate host-specific draft.

## Outstanding development inventory

These 27 candidates consolidate historical discussions, partial coverage and deferred requirements. They are not 27 lost completed documents or newly approved implementation tasks.

| Candidate | State |
|---|---|
| Canonical umbrella protocol specification | Partial |
| Consolidated governance specification | Partial |
| Artifact record model | Partial |
| Project/repository registry specification | Planned |
| Registry schema | Planned |
| Formal handoff manifest schema | Template exists |
| Formal transfer receipt schema | Partial |
| Export manifest schema | Proposed |
| Acceptance record schema | Proposed |
| Exception record schema | Proposed |
| Audit event schema | Proposed |
| Public safety policy | Distributed coverage |
| Recovery/resumption procedure | Partial |
| Historical conversation recovery | Partial |
| Artifact completeness audit procedure | Planned |
| Artifact completeness audit record | Planned |
| Canonical checkpoint specification | Planned |
| Machine-readable checkpoint format | Planned |
| Compact continuation handoff template | Partial |
| Independent reconciliation record template | Proposed |
| Session closeout procedure | Planned |
| Native Codex archive integration specification | Planned |
| Progressive disclosure/retrieval policy | Planned |
| Session archive inventory | Deferred |
| Session archive completeness ledger | Deferred |
| Session archive exception records | Deferred |
| Deterministic archive reconciliation tooling | Deferred |

## Governance and boundaries

AGENTS.md establishes phase authorization, owner-facing summaries, AI independence and deferred archive completeness reconciliation. The root file-first workflow has older approval wording and document-control status; reconcile with owner approval rather than silently superseding it.

Preserve Git-backed exact artifact transfer and owner approval without making the owner a routine courier. Reduce unnecessary model-mediated reads/writes and token use. Govern the existing native Codex /archive; do not implement a replacement. Checkpoint-oriented continuity, progressive disclosure and local persistence remain design directions. Respect ACMP, KGI, PEIS, DAIOP, BGF and Project_Cleanup ownership boundaries. The portfolio master action list belongs to Project_Cleanup.

## Evidence sources

- extracted_chats/GACP Approval Model (Markdown and raw JSON)
- extracted_chats/GACP handoff verification (Markdown and raw JSON)
- extracted_chats/Governed Artifact Continuity Protocol (Markdown and raw JSON)
- extracted_chats/Optimize GACP Handoffs (Markdown and raw JSON)
- extracted_chats/Repository Description Writing (Markdown and raw JSON)
- extracted_chats/Workflow Approval Process (Markdown and raw JSON)
- AGENTS.md, README.md, PROJECT_STATUS.md, GACP_File_First_Governed_Handoff_Workflow.md, operationalization assessment and existing templates.
- Historical branch inventory and original receipt commit cited above.

## Next steps

Use this register as a bounded input to project status and README review. Group future work into governance reconciliation, checkpoint continuity, archive completeness, formal record contracts, and registry/completeness auditing. Obtain appropriate phase authorization before implementation. Historical acceptance evidence was not rerun in this reconciliation. No claim of production readiness or absolute archive completeness is made.
