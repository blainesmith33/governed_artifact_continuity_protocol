# Governed Artifact Continuity Protocol (GACP)

The **Governed Artifact Continuity Protocol (GACP)** is a reusable governance and operational framework for preserving approved work as it moves between ChatGPT, GitHub, and local Codex environments.

GACP defines how documents, specifications, decisions, policies, plans, templates, code, and other AI-assisted project artifacts become durable, authoritative project records without losing their approval, ownership, provenance, meaning, integrity, or history.

> **Core question:** How can we prove that the work we approved became the correct durable artifact, in the correct repository, with its meaning, history, and integrity intact?

## Project Status

GACP has progressed beyond the conceptual stage. The repository contains a **foundational governance model and a working first-generation operational implementation** for bounded, file-first handoffs between ChatGPT, Git/GitHub, and local Codex environments.

The current implementation includes:

- Repository-level agent bootstrap and operating rules in `AGENTS.md`.
- A documented file-first governed handoff workflow.
- Machine-readable operation-manifest and result-receipt templates.
- A dependency-free `bin/gacp` runner for manifest validation, repository preflight, scope and safety checks, exact staging, authorized commits, normal pushes, and verification.
- A reversible `bin/gacp-codex-profile` adapter for bounded cross-repository Codex execution.
- Automated tests for the runner, Git actions, and Codex profile adapter.
- Historical handoffs, operation manifests, result receipts, and acceptance evidence.

A cross-session, cross-repository execution acceptance run recorded **PASS** on 2026-08-08. It exercised two fresh Codex sessions, verified local and remote commits, confirmed a clean final working tree, and recorded zero routine manual approval prompts. This demonstrates that bounded routine work need not require a separate owner prompt for every command. It does **not** remove meaningful owner authorization gates or prove that every possible operation can run without intervention.

GACP is **not yet a complete, production-ready continuity platform**. The repository does not demonstrate a finished project/repository registry, portfolio-wide artifact-completeness audit, automated ChatGPT conversation ingestion, session-pressure monitor, automatic Chat/Work/Codex routing, or a complete checkpoint lifecycle integrated with native Codex `/archive`.

The later checkpoint-oriented direction discussed in the archived design conversations—compact current state, separate session history from project checkpoints, progressive disclosure of hot/warm/cold information, and lazy retrieval of raw transcripts—is a **design direction, not an implemented capability**. The existing manifest-driven operational kit remains the implemented baseline.

One governance-document discrepancy remains visible: `AGENTS.md` identifies `GACP_File_First_Governed_Handoff_Workflow.md` as the owner-approved operating baseline, while that workflow's own document-control block still says “Proposed for owner review.” The approval status should be reconciled in the source document and governance record rather than silently inferred here.

Accordingly, GACP is best described as **foundational governance plus a tested operational prototype, with the next continuity/checkpoint design and broader productionization still in progress**.

The December 9, 2026 [artifact reconciliation](docs/GACP_Artifact_Reconciliation_2026-12-09.md) restored the original operational-kit merge receipt with an identical Git blob hash, recorded two unavailable historical v0.1 manifests as recovery exceptions, and preserved 27 outstanding development candidates. These candidates are not lost completed files or newly authorized tasks. The reconciliation was a targeted manual review, not proof of automated or exhaustive archive completeness.

See [PROJECT_STATUS.md](PROJECT_STATUS.md) for the current baseline, limitations and next priorities.

## Why GACP Exists

Substantial project work can be produced during AI-assisted conversations without ever becoming part of the durable project record.

An important architectural decision may exist in ChatGPT but not in GitHub. A GitHub artifact may not be present in the authorized local clone. A local file may contain uncommitted work. Several similar documents may exist without proof of which is authoritative. An AI assistant may then reason from incomplete repository contents because essential decisions remain trapped in previous conversations.

AI-assisted projects commonly distribute their working knowledge across:

- Active and archived ChatGPT conversations
- Generated or downloaded files
- GitHub repositories, branches, and pull requests
- Local repository clones
- Uncommitted working-tree changes
- Multiple GitHub accounts and repository owners
- Multiple machines and Codex environments
- Decisions remembered by participants but never formally recorded

These environments do not automatically remain synchronized. Without a governed preservation process, approved work can be lost, copied incorrectly, silently rewritten, stored in the wrong repository, duplicated into competing sources of truth, or separated from the evidence needed to understand its origin and authority.

GACP closes this gap by treating artifact preservation as a governed lifecycle rather than an informal act of copying and pasting.

## Mission

GACP provides a repeatable and auditable method for converting approved work into durable, version-controlled project artifacts while preserving the relationship between:

- The artifact
- Its source
- Its owning project
- Its approval
- Its canonical repository location
- Its Git history
- Its remote publication state
- Its local availability
- Its later revisions or supersession

The intended outcome is a project environment in which the repository—not conversational memory—is the durable record of approved artifacts.

ChatGPT may remain the environment in which ideas are explored, language is drafted, systems are designed, and decisions are discussed. Material does not become authoritative merely because it appeared in a conversation. It becomes an official project artifact only through the applicable approval, preservation, validation, and publication process.

## What GACP Governs

GACP is expected to govern the complete path from approved conversational work to a verified project artifact.

### ChatGPT-to-Repository Preservation

The protocol determines the correct project, repository, directory, filename, format, and artifact status before approved content is written into the project record.

Exploratory reasoning, brainstorming, abandoned alternatives, and unapproved drafts remain distinct from authoritative documentation.

### Approval and Authority

GACP requires an identifiable approval point before conversational content becomes an official artifact. A project's governance model determines who can approve an artifact and what form that approval must take.

The protocol must distinguish between approval of:

- Exact wording
- The underlying decision or intent
- A specific adaptation
- A reconstruction from historical material
- A derivative document or summary

AI systems and automation may assist with the process, but they do not silently grant authority to content.

### Content Integrity

When exact preservation is required, GACP must prevent silent rewriting, summarization, normalization, or formatting changes. Integrity may be verified through SHA-256 or another appropriate cryptographic mechanism.

When transformation is intentional, the resulting artifact must disclose what changed and how it relates to the source.

GACP distinguishes among:

- **Exact-content artifacts** — intended to preserve approved source bytes or content exactly
- **Approved adaptations** — intentionally modified versions approved for preservation
- **Reconstructed artifacts** — assembled from incomplete or distributed historical evidence
- **Derivative documents** — new works based on one or more governed sources
- **Summaries** — condensed representations that do not claim exact reproduction

### Repository Placement and Ownership

Every governed artifact belongs to an identified project and must remain in the repository that owns it.

The GACP repository contains the reusable continuity system: protocol rules, lifecycle definitions, schemas, registries, procedures, audit formats, validation requirements, templates, and supporting automation. It does not become a duplicate warehouse for the canonical documentation of every governed project.

### Git and GitHub Controls

GACP governs how artifacts enter version control and how evidence of that transition is preserved. Applicable controls may include:

- Verifying repository identity and working-tree state
- Selecting the correct branch and remote
- Reviewing the intended file and diff
- Separating unrelated changes
- Running required validation
- Creating meaningful commits
- Using pull requests where required
- Recording commit and pull-request identifiers
- Confirming publication to the authorized remote
- Verifying local and remote synchronization

The protocol is adaptable. A small personal repository may permit direct commits to its canonical branch, while a higher-risk project may require feature branches, review, and pull requests.

### Local Codex Synchronization

Publication to GitHub does not prove that the local environment used by Codex contains the artifact.

GACP therefore verifies the authorized local repository path, configured remote, checked-out branch, current commit, working-tree state, divergence from the remote, and availability of required artifacts.

This is essential because local reasoning is only as complete as the project information accessible in the working environment.

### Historical Conversation Recovery

GACP supports the recovery of approved work that exists only in earlier ChatGPT conversations.

Historical recovery must not manufacture certainty. A recovered artifact must disclose whether it is:

- An exact reproduction of identifiable approved content
- A reconstruction assembled from multiple sources
- A later restatement of an earlier decision
- A partial recovery
- An unresolved candidate awaiting human review

If provenance, completeness, or exactness cannot be demonstrated, that limitation remains visible.

### Completeness Audits

GACP compares the artifacts expected to exist with those actually present in their owning repositories.

A completeness audit may identify:

- Artifacts present and verified
- Artifacts present but outdated
- Artifacts stored in the wrong location
- Duplicate or conflicting artifacts
- Artifacts mentioned in conversations but absent from repositories
- Repository files with unclear conversational origins
- Approved decisions that were never documented
- Unresolved drafts
- Artifacts that cannot yet be recovered

The result is an evidence-based account of repository completeness and known gaps—not an unsupported declaration that documentation is complete.

### Project and Repository Registry

GACP is expected to maintain a registry describing governed projects and their repository relationships. Registry data may include:

- Project name, identifier, and purpose
- Responsible owner
- GitHub account or organization
- Canonical repository and branch
- Authorized local repository path
- Documentation locations
- Applicable governance model
- Expected artifact inventory
- Onboarding and audit status
- Known continuity exceptions

This makes multi-project, multi-account, and multi-owner work explicit and reduces the risk of publishing an artifact under the wrong identity or authority.

### Account and Environment Transitions

GACP governs transitions between GitHub accounts, repository owners, machines, local clones, and Codex environments.

Before a transition, the existing state must be understood. Afterward, the new identity, permissions, repository owner, remote, branch, local destination, and ownership boundary must be verified before changes are made.

## Artifact Lifecycle

A mature GACP implementation is expected to define the following lifecycle:

1. **Identified** — Content with potential project value has been located.
2. **Classified** — Project ownership, artifact type, and relationship to existing records have been determined.
3. **Reviewed** — The content has been examined for correctness, relevance, duplication, and sensitivity.
4. **Approved** — An authorized person has approved preservation or a specific adaptation.
5. **Prepared** — The repository file, metadata, and intended location have been established.
6. **Validated** — Applicable structural, content, formatting, and integrity checks have passed.
7. **Committed** — The artifact has entered Git history in the correct repository.
8. **Published** — The authorized commit or pull request has reached the correct GitHub remote.
9. **Synchronized** — Required local repositories contain the published artifact.
10. **Verified** — Evidence confirms that the expected artifact is present and correct.
11. **Maintained** — Later changes follow the applicable versioning and approval rules.
12. **Superseded or Retired** — Obsolete material remains traceable or is removed under an authorized retention policy.

These states must be defined precisely enough that a person or automation can report an artifact's actual condition without implying that unfinished work is complete.

## Core Principles

### Human Authority

AI and automation may assist with drafting, classification, validation, comparison, and repository operations, but authority remains with the authorized human or governance role.

### Repository Ownership

Each project owns its authoritative artifacts. GACP governs continuity without taking ownership away from the project.

### Provenance Without False Certainty

Source and lineage information should be preserved whenever available. Uncertainty must be disclosed rather than concealed.

### No Silent Transformation

Content must not be rewritten, summarized, reformatted, or "improved" during preservation without disclosure and any required renewed approval.

### Verifiable Integrity

Claims about exact content, publication, synchronization, and completeness should be supported by reproducible checks.

### Separation of Draft and Authority

Exploratory conversation remains distinct from approved project documentation.

### Visible Exceptions

Missing sources, failed validation, ambiguous ownership, unresolved conflicts, and incomplete recovery remain visible until resolved or formally accepted.

### Minimal Duplication

Canonical artifacts should have one clearly identified authoritative location. Registries and indexes may reference them without creating uncontrolled competing copies.

### Repeatability

The process should apply consistently across projects, repositories, accounts, owners, machines, and authorized environments.

### Recoverability

Governed state and artifact history should remain recoverable after a tool failure, account transition, machine loss, or interrupted workflow.

## Evidence and Auditability

A governed operation must produce enough evidence for an authorized person or system to understand what occurred. Depending on the operation, that evidence may include:

- Source and approval references
- Target repository paths
- File hashes
- Validation results
- Git diffs
- Commit identifiers
- Branch and remote information
- Pull-request links
- Synchronization results
- Timestamps
- Exceptions and unresolved discrepancies

GACP requires sufficient and honest evidence. It does not demand impossible proof or allow limitations to be hidden.

## Relationship to Other Systems

GACP has a specific responsibility within the broader governed system landscape.

### AI Chat Migration Protocol (ACMP)

ACMP governs the ingestion, extraction, verification, organization, and packaging of knowledge from AI conversations for migration or reuse.

ACMP may produce artifacts that GACP then preserves. GACP does not replace ACMP's knowledge-migration responsibilities.

### Business Governance Framework (BGF)

BGF defines how a business is governed, including roles, authority, policy, operations, compliance responsibilities, knowledge, and AI use.

BGF may determine who has authority to approve a business artifact. GACP then applies the continuity controls needed to preserve it correctly.

### Knowledge Governance Infrastructure (KGI)

KGI governs broader knowledge infrastructure, stewardship, validation, and responsible knowledge handling.

GACP supports KGI by keeping approved knowledge artifacts traceable and available across the environments in which they are created and maintained.

### Chat Intelligence and Continuity System (CICS)

CICS addresses conversation intelligence and contextual retrieval. GACP governs the authority, integrity, placement and preservation of resulting project artifacts and checkpoints; it does not replace general conversation indexing or retrieval. Portfolio planning, infrastructure and distributed orchestration likewise remain with their owning systems.

### Governed Project Repositories

Each governed project retains its own documentation. GACP records how repositories are onboarded, verified, audited, and synchronized; it does not replace them.

## Initial Real-World Validation

Governed recovery and documentation of existing project repositories is an initial real-world validation objective. The bounded operational kit has already been implemented and historically tested; broader portfolio recovery and registry-based auditing remain incomplete.

The initial effort is intended to:

1. Establish the GACP repository and foundational governance.
2. Identify and register currently governed projects.
3. Record repository owners, canonical branches, remotes, and authorized local paths.
4. Inspect documentation already present in each repository.
5. Identify artifacts known or expected to exist from prior ChatGPT work.
6. Determine which approved artifacts remain available only in conversations.
7. Recover approved material into the correct owning repositories.
8. Classify reconstruction and provenance limitations honestly.
9. Verify file contents, Git history, remote publication, and local synchronization.
10. Produce evidence of repository completeness and unresolved gaps.
11. Document the onboarding and audit procedure used.
12. Repeat the governed process across Blaine's and Kimberly's GitHub environments under explicit account and ownership controls.
13. Refine the protocol based on problems discovered during real use.

This turns repository recovery from a one-time cleanup into the first practical validation of a reusable continuity system.

## Expected Repository Components

As the project matures, this repository may contain:

- A governing protocol specification
- Artifact lifecycle and classification models
- Approval and authority requirements
- Repository onboarding procedures
- Account and environment transition procedures
- Project and repository registry schemas
- Expected-artifact inventory templates
- Historical conversation recovery procedures
- Completeness-audit templates
- Provenance and lineage record formats
- Integrity-verification procedures
- Branch, commit, review, and pull-request rules
- Local synchronization checks
- Exception and discrepancy ledgers
- Recovery and rollback procedures
- Configuration examples
- Validation scripts
- Audit-report generators
- Constrained automation for repeatable checks

Automation supports the governed process; it does not become the source of governance. Automated actions remain constrained by project ownership, authorization, validation, and audit requirements.

## Codex execution adapter

GACP includes a reversible user-scope Codex profile adapter for governed work that begins in another
repository. It preserves the user's base configuration, supplies the GACP bootstrap path privately,
uses a workspace-based permission profile with a narrow GitHub allowlist, and keeps technical
permissions separate from owner authorization. Setup, verification, disablement, and fresh-session
acceptance are documented in [docs/GACP_Codex_Execution_Adapter.md](docs/GACP_Codex_Execution_Adapter.md).

The recorded acceptance evidence at
[`evidence/2026-08-08/git-state-convergence-correction.json`](evidence/2026-08-08/git-state-convergence-correction.json)
reports PASS for two fresh sessions. The test covered inspection, editing, validation, governed result
generation, exact staging, commit, normal push, remote-ref verification, and an idempotent fresh-session
rerun. Both the GACP repository and disposable target repository ended with local and remote commits
aligned and clean working trees. The measured routine manual-prompt count was zero.

This is evidence for that tested scenario, not a universal guarantee. The profile remains
`on-request`; technical auto-review is bounded by the configured workspace and allowlist, while
owner approval remains required for content acceptance, scope changes, exceptions, and actions not
authorized by the operation manifest.

In the demonstrated controller-managed workflow, fresh Codex sessions edit and validate authorized candidate files while Git metadata remains protected. A trusted host controller independently checks candidate scope and invokes the GACP runner for exact staging, commits, normal pushes and remote-ref verification. A second fresh session verifies convergence and idempotence. This separates technical execution capability from owner authority.

Public operation manifests use `runtime-repository-root` instead of publishing machine-specific
checkout paths. The runner resolves that token to the repository in which it is invoked and continues
to verify repository, remote, branch, upstream, baseline, scope, and publication authority.

## What GACP Is Not

GACP is not:

- A general AI-chat migration platform
- A business-governance framework
- A replacement for Git or GitHub
- A universal document-management system
- A repository containing copies of every governed project's artifacts
- An automatic declaration that every ChatGPT response is authoritative
- A guarantee of perfect provenance where evidence is unavailable
- Permission for AI systems to publish unapproved content
- A requirement that every project use an identical Git workflow

GACP establishes shared continuity requirements while allowing project-specific controls to reflect ownership, risk, maturity, and operational needs.

## Success Criteria

GACP succeeds when it can answer, with evidence:

- What artifacts should a project contain?
- Which expected artifacts are present?
- Which approved artifacts remain trapped in conversations?
- Which repository owns each artifact?
- Which file is canonical?
- Who approved it?
- Does the repository file match the approved content?
- Has it been committed and published?
- Does the authorized local repository contain it?
- Are conflicting or superseded versions present?
- What remains missing, uncertain, or unresolved?
- Can the process be repeated for another owner or repository without inventing a new workflow?

At the broader level, success means that important work is no longer dependent on the continued accessibility of a particular conversation, account, machine, or AI context. Approved artifacts become durable project assets with traceable history and demonstrable continuity.

## Development Direction

The next GACP work should build on the existing operational kit rather than repeat the completed
communication proof or replace the runner without a demonstrated need.

1. **Resolve governance metadata.** Reconcile the approval status/version of the file-first workflow
   between its document-control block and `AGENTS.md`.
2. **Define the checkpoint model.** Specify the minimum authoritative project checkpoint, its
   lifecycle, ownership, update rules, and relationship to operation manifests and result receipts.
3. **Separate history from current state.** Define how native Codex `/archive` session history is
   referenced without making every future session reread the full transcript. Do not implement a
   replacement for the native command.
4. **Apply progressive disclosure.** Define compact hot state, selectively retrieved warm state, and
   cold source archives. Raw transcripts remain provenance/evidence, not routine working context.
5. **Reduce unnecessary model-mediated Git traffic.** Preserve the existing governed Git path where
   it provides durable inter-agent communication, but avoid repeated full-document reads, duplicate
   summaries, and large transcript/result transfers when a small checkpoint or reference is enough.
6. **Validate on real work.** Use a bounded real operation to test checkpoint creation, closeout,
   reconciliation, and fresh-session resumption. Record measured token/interaction savings rather
   than assuming them.
7. **Add registries and broader audits only when scoped.** Define the minimum project/repository
   inventory and artifact-completeness functions GACP owns, while keeping general chat ingestion,
   trusted-knowledge promotion, project planning, and system orchestration within their respective
   systems.

The remaining work can be grouped into governance reconciliation, checkpoint-oriented continuity, session archive completeness, formal record contracts, and registry/artifact completeness. Revalidate the existing unit tests and live Codex compatibility before relying on the baseline for new operational phases. Archive completeness must be implemented and proven under AGENTS.md before it is claimed enforced; local archival and public transcript publication are separate decisions.

The checkpoint model, token/session monitoring, automatic work routing, and broader portfolio
reconciliation remain planned or exploratory until corresponding tracked implementation and
acceptance evidence exists.

## Summary

GACP ensures that approved AI-assisted work survives beyond the conversation in which it was produced.

It establishes a controlled path from ChatGPT to the correct project repository, through GitHub, and into synchronized local Codex environments. Throughout that path, it preserves approval, ownership, provenance, integrity, version history, and audit evidence.

GACP is ultimately a continuity protocol for turning approved conversational work into durable, verifiable project assets.
