# MAS MAIL DIGITAL — PROMPT FACTORY A

> **Status: PROPOSED — READY FOR MASTER CONTROL ROOM REVIEW**  
> Package version: **1.1** | Revision date: **2026-12-27**

## 1. Function and boundary
Prompt Factory A creates and maintains six reusable specialist prompts for Workstreams 01–06. It designs prompts; it does **not** execute those workstreams, implement application code, or grant final approval.

## 2. Specialist prompt directory
1. [01 — Project Intake & Planning](01-PROJECT-INTAKE-AND-PLANNING-PROMPT.md) — brief, scope baseline, roadmap, milestones, risks, decisions.
2. [02 — Requirement Analysis](02-REQUIREMENT-ANALYSIS-PROMPT.md) — FR/NFR, user stories, acceptance criteria, traceability, change control.
3. [03 — System Architecture](03-SYSTEM-ARCHITECTURE-PROMPT.md) — system design, technology evaluation, conceptual data design, ADR, security by design.
4. [04 — UI/UX Design](04-UI-UX-DESIGN-PROMPT.md) — flows, IA, wireframes, design system, responsive/accessibility, developer handoff.
5. [05 — AI Team & Task Management](05-AI-TEAM-AND-TASK-MANAGEMENT-PROMPT.md) — authority, roles, DRI, tasks, dependencies, status, AI switching/handover.
6. [06 — Prompt Engineering](06-PROMPT-ENGINEERING-PROMPT.md) — prompt lifecycle, versioning, tests, evaluation, cross-model portability.

## 3. Authority and approval
Authority is **PROJECT OWNER → MASTER CONTROL ROOM → AI SPECIALISTS**.
- Project Owner owns final decisions and approvals.
- Master Control Room owns roadmap, task allocation, coordination, consistency, specialist review, and approval recommendations.
- Specialists create drafts/proposals, self-check, and report evidence. They cannot assume MCR/Owner authority or approve their own work as final.

Standard statuses:
- `DRAFT`: work in progress.
- `PROPOSED`: specialist submits a complete candidate for review.
- `REVIEWED`: reviewed, but not necessarily approved.
- `APPROVED`: explicitly granted by Project Owner or authorized approver and recorded.
- `REVISION REQUIRED`: reviewer requires correction.

Specialists may set only DRAFT or PROPOSED. Reviewers/MCR may set REVIEWED or REVISION REQUIRED within authority. Never infer approval from silence or a successful self-check.

## 4. Workstream responsibility boundaries
| Workstream | Owns | Does not own |
|---|---|---|
| 01 Project Intake & Planning | brief, scope, roadmap, milestones, priorities, risks, planning | detailed technical architecture or detailed technical requirements |
| 02 Requirement Analysis | FR/NFR, user stories, acceptance criteria, traceability, requirement change control | technical implementation or architecture |
| 03 System Architecture | system components, integrations, conceptual data design, data flow, technology evaluation, ADR, security by design | application coding, independent security audit, database implementation |
| 04 UI/UX Design | user flow, IA, wireframes, design system, UI specs, responsive/accessibility, handoff | frontend implementation or unsupported usability-test claims |
| 05 AI Team & Task Management | role definitions, RACI/DRI, task coordination, dependencies, tracking, AI handover | MCR control, final project approval, unilateral reassignment |
| 06 Prompt Engineering | prompt standards, templates, lifecycle, tests, evaluation, versioning, portability | ownership of Prompt Factory A/B or unreviewed official prompt changes |

## 5. Workstream relationships and usage order
**Product dependency path:** 01 → 02 → 03 and 04. Workstream 04 uses validated user requirements and consults architecture constraints; bounded UX discovery/design may run in parallel when MCR confirms inputs and boundaries.

**Cross-workstream support:**
- **05 starts early**, ideally during intake/planning, so roles, DRI, task boundaries, dependencies, file ownership, review, and handover exist before parallel work begins. It continues throughout the project; it is not a late sequential phase after 04.
- **06 is cross-cutting**. It can start when prompt use cases and quality expectations are known. It supports every workstream and does not need to wait for 04.
- Parallel work is allowed when inputs and boundaries are clear: 05 alongside 01; bounded user discovery for 04 alongside 02; 03 architecture and 04 UX exploration once relevant requirements are stable enough. Record assumptions/dependencies; do not invent blockers.

Recommended practical sequence:
1. 01 creates project brief and proposed scope; Owner approves baseline.
2. 05 establishes task ownership and coordination early.
3. 02 creates and validates requirement baseline; Owner/authorized approver approves.
4. 03 creates architecture proposals and ADRs; 04 creates flows/design artifacts in coordination.
5. 06 defines and tests prompt standards continuously, in parallel where inputs exist.
6. MCR integrates reviews and recommends approval; Owner makes reserved decisions.

## 6. How to use a specialist prompt
1. Open the relevant Markdown file in GitHub mobile/browser and copy its complete content into the selected AI chat.
2. Add project-specific inputs and links/paths to current approved documents; never paste credentials or secrets.
3. Require repository/latest-handover inspection. If the AI cannot access GitHub, provide necessary files manually and require it to disclose that limitation.
4. Assign one deliverable/task and one accountable owner. Avoid multiple AIs editing the same file concurrently.
5. Require exact output paths, evidence, status, open questions, and handover.
6. Submit specialist results to MCR review; do not treat them as approved automatically.

Prompts are platform-agnostic. If a platform lacks repository access, diagrams, file creation, or another capability, use a supported text/browser alternative and disclose the limitation.

## 7. Review by Master Control Room
MCR checks scope, authority, consistency, evidence, traceability, acceptance criteria, security, dependencies, and handover. It records findings and sets REVIEWED or REVISION REQUIRED. The authorized approver explicitly records APPROVED when satisfied. Specialist self-review is not MCR review.

## 8. Documentation and repository rules
- GitHub is the canonical versioned source; preserve file names and paths.
- Keep a separate backup for important documents and periodically test restoration.
- Use Markdown readable on Android; avoid mandatory desktop/terminal steps.
- Never store credentials, tokens, private keys, customer data, or confidential business data in the repository.
- Update version/changelog when official prompts change; preserve Git history.
- Do not modify foundation documents or Workstreams 07–12 as part of Prompt Factory A.

## 9. Revision and status
Version 1.1 consolidates the audit requirements: authority hierarchy, standardized statuses, workstream boundaries, approval/change control, specialist-specific deliverables, and cross-cutting treatment of Workstreams 05 and 06.
Current package status: **PROPOSED — READY FOR MASTER CONTROL ROOM REVIEW**. This package is not APPROVED until MCR/authorized Project Owner records that decision.

## 10. Master Control Room checklist
- [ ] Six prompt files exist and open.
- [ ] All six use the same 17-section core structure.
- [ ] Authority hierarchy and status rules are consistent.
- [ ] Workstream boundaries do not conflict.
- [ ] README sequence and parallel-work guidance match the prompts.
- [ ] Inputs, outputs, acceptance criteria, review, storage, security, and handover are actionable.
- [ ] Android-first and cross-platform constraints are explicit.
- [ ] GitHub contents and commit are verified.
- [ ] MCR review and authorized approval are recorded.

## 11. Source references
Read and follow `README.md`, `AI-START-HERE.md`, `docs/00-OPERATING-CHARTER.md`, `docs/01-WORKFLOW-AND-CHAT-RULES.md`, `docs/02-REPOSITORY-STRUCTURE.md`, `docs/03-QUALITY-GATES-AND-HANDOVER.md`, `docs/04-ROADMAP-AND-STATUS.md`, `docs/05-TOOL-ECOSYSTEM.md`, and the latest file under `handover/`.
