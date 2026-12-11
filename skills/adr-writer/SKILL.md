---
name: adr-writer
description: Write, review, and maintain Architecture Decision Records for software projects. Use when an agent must research a codebase, plan architectural changes from project requirements, ask clarifying questions, compare options, document accepted or rejected architecture decisions, create initial ADRs, create follow-up ADRs that supersede or amend earlier ADRs, or enforce ADR atomicity and immutability.
---

# ADR Writer

Use this skill to produce Architecture Decision Records (ADRs) that are clear, atomic, traceable, and useful to future maintainers.

An ADR records one architecturally significant decision, why it was made, what alternatives were considered, and what consequences follow. It is not a design document, implementation plan, ticket, meeting transcript, or changelog.

## Core Rules

- Treat each ADR as immutable once its status becomes `Accepted` or `Rejected`.
- Never edit the substance of an accepted or rejected ADR. Fix spelling, broken links, or formatting only if this is explicitly allowed by the repository's ADR policy and does not change meaning.
- Change, reverse, narrow, expand, or supersede a previous ADR only by writing a new follow-up ADR that references the earlier ADR.
- Make each ADR atomic: one decision, one context, one set of consequences.
- Do not combine unrelated decisions, even if they are part of the same project.
- Prefer several small ADRs over one broad ADR when decisions can vary independently.
- Separate facts, assumptions, constraints, options, decision rationale, and consequences.
- Write for future readers who were not present during the decision.
- Preserve rejected alternatives and tradeoffs; they are often the most valuable part of the record.
- Do not use an ADR to justify a decision after the fact without documenting real alternatives and uncertainty.

## When To Write An ADR

Write an ADR when a decision is hard to reverse, cross-cutting, expensive, security-relevant, performance-relevant, operationally significant, or likely to be questioned later.

Good ADR candidates include:

- Selecting an architecture style, deployment model, datastore, queue, API pattern, auth model, dependency, framework, runtime, or protocol.
- Changing service boundaries, data ownership, tenancy, consistency guarantees, or integration patterns.
- Establishing non-obvious coding conventions that affect many contributors.
- Accepting a significant risk, limitation, migration cost, or operational burden.
- Rejecting a plausible approach that future teams may reconsider.
- Superseding, amending, or narrowing a prior decision.

Do not write an ADR for:

- Routine implementation details local to one small component.
- Bug fixes with no durable architecture impact.
- Pure task tracking, milestones, estimates, assignments, or delivery status.
- Meeting notes, brainstorming transcripts, or raw research dumps.
- Decisions already captured adequately by existing ADRs unless a new decision changes them.

## Research Workflow

Before writing, build enough project context to make the ADR accurate and defensible.

1. Identify the requirement.
   - Restate the business or technical goal in one or two sentences.
   - Separate required outcomes from proposed solutions.
   - Note explicit constraints: timeline, budget, compliance, compatibility, scale, performance, security, operability, team skill, migration tolerance.

2. Inspect the repository.
   - Find existing ADRs: `docs/adr`, `docs/adrs`, `adr`, `architecture/decisions`, or repository-specific equivalents.
   - Read the ADR template, numbering convention, status vocabulary, and existing style before creating a new file.
   - Search for architecture docs, README files, design docs, API specs, deployment manifests, IaC, package manifests, CI config, database migrations, observability config, and security policy.
   - Identify current dependencies, runtime versions, frameworks, data stores, infrastructure assumptions, and service boundaries.
   - Trace the code paths affected by the requirement. Prefer concrete code references over assumptions.

3. Review prior decisions.
   - Identify ADRs that constrain, conflict with, or are superseded by the new decision.
   - Determine whether the new decision is initial, additive, corrective, superseding, or rejecting a previously proposed path.
   - Preserve prior ADRs unchanged. Link to them from the new ADR.

4. Model the architecture impact.
   - Identify affected components, interfaces, data flows, ownership boundaries, operational procedures, failure modes, and migration paths.
   - Call out cross-cutting impact: security, privacy, performance, reliability, scalability, maintainability, accessibility, observability, cost, compliance, developer experience, and supportability.
   - Distinguish current-state facts from expected future-state behavior.

5. Compare options.
   - Include the status quo as an option unless it is impossible.
   - Include at least two realistic alternatives for significant decisions.
   - Compare options against decision drivers, not personal preference.
   - Be explicit about why rejected options were not chosen.

6. Validate before finalizing.
   - Check whether the decision conflicts with existing code, docs, ADRs, contracts, deployment assumptions, or organizational constraints.
   - If evidence is weak, state assumptions and ask clarifying questions rather than inventing certainty.
   - If implementation has already happened, verify the ADR describes actual behavior or clearly labels the decision as proposed.

## Planning Architecture Changes From Requirements

Use the requirement to derive the architecture plan before drafting the ADR.

1. Convert requirements into decision drivers.
   - Functional drivers: user-visible behavior, APIs, workflows, data needs, integration needs.
   - Quality drivers: latency, throughput, availability, durability, consistency, security, privacy, maintainability, testability, deployability, portability.
   - Organizational drivers: team ownership, operational maturity, support model, vendor policy, deadlines, skill availability.

2. Define boundaries.
   - Identify what is inside the decision and what is deliberately out of scope.
   - Keep implementation sequencing, task breakdown, and release planning out of the ADR unless they materially affect the decision.
   - Split the ADR if one requirement forces multiple independent architecture choices.

3. Map current architecture.
   - Identify existing modules, services, tables, APIs, event streams, dependencies, and deployment units.
   - Note coupling, known pain points, extension points, migration constraints, and tests that describe current behavior.

4. Develop candidate designs.
   - Include the smallest viable change that satisfies the drivers.
   - Include at least one conservative option and one more ambitious option when appropriate.
   - Avoid strawman alternatives. Rejected options should be plausible.

5. Evaluate candidates.
   - Compare tradeoffs using the same criteria for every option.
   - Consider reversibility: one-way doors need stronger evidence than reversible choices.
   - Account for migration cost, operational load, failure handling, backwards compatibility, rollback, data retention, observability, and security controls.

6. Select and scope the decision.
   - Choose one option and state the decisive reasons.
   - Record known costs and risks rather than hiding them.
   - List consequences that future teams can verify.

## Clarifying Questions

Ask questions before writing when missing information could change the decision, options, status, or scope. Do not ask questions whose answers can be discovered from the repository with reasonable effort.

Prioritize questions by architectural impact:

1. Decision scope.
   - "Is this ADR intended to decide only the storage technology, or also the data ownership and migration strategy?"
   - "Should this ADR cover the public API contract, or should that be a separate decision?"

2. Status and authority.
   - "Is this documenting an already accepted decision, a proposed decision, or a rejected option?"
   - "Who is the decision owner or approving group for this repository's ADR process?"

3. Requirements and constraints.
   - "What are the hard requirements for latency, availability, durability, compliance, or backwards compatibility?"
   - "Are there vendor, licensing, hosting, data residency, or cost constraints?"

4. Existing architecture.
   - "Which existing ADRs or architecture documents must this decision preserve or supersede?"
   - "Are there production systems, clients, integrations, or data migrations that constrain the change?"

5. Alternatives.
   - "Which options have already been considered and rejected, and why?"
   - "Is maintaining the status quo a valid option?"

6. Consequences and rollout.
   - "What migration, rollback, monitoring, or operational requirements must be recorded as consequences?"
   - "Which teams will own implementation and operations after this decision?"

Structure questions so the user can answer efficiently:

- Ask only the smallest set needed to proceed.
- Group questions by theme when asking more than three.
- Prefer concrete choices over broad open-ended prompts.
- Explain why each answer matters if the question is not obviously necessary.
- If blocked, state the assumption you will use if the user wants you to proceed without an answer.

## ADR Atomicity

An ADR is atomic when it can be accepted, rejected, superseded, or understood independently.

Use one ADR per decision when:

- Different options could be chosen independently.
- Different stakeholders own the decisions.
- Different parts of the system are affected.
- Different timelines or rollout strategies apply.
- One decision might later be superseded without changing the other.

Split broad topics into separate ADRs. For example:

- Choose PostgreSQL for transactional storage.
- Use logical replication for read model updates.
- Store uploaded files in object storage.
- Use signed URLs for direct client upload.

Do not combine these into one "storage architecture" ADR if each decision has distinct options and consequences.

## Immutability And Follow-Up ADRs

Once an ADR is `Accepted` or `Rejected`, preserve it as historical record.

Allowed actions on accepted or rejected ADRs:

- Add a new ADR that references it.
- Mark the new ADR as superseding, amending, or replacing the old decision.
- Update indexes or summary tables if the repository uses them.
- Optionally add non-substantive metadata links if the repository policy explicitly allows it.

Disallowed actions on accepted or rejected ADRs:

- Rewriting context, decision, options, or consequences.
- Changing rationale to match later opinions.
- Removing rejected alternatives.
- Changing status from `Accepted` to `Superseded` inside the original ADR unless the repository's established process explicitly requires status back-links. Prefer status back-links in the new ADR or ADR index.
- Editing the original ADR to make a new decision.

Follow-up ADRs must include:

- A clear reference to the prior ADR: `Supersedes ADR-0005`, `Amends ADR-0008`, or `Revisits ADR-0012`.
- What changed since the prior decision.
- Which parts of the prior decision remain valid.
- Which parts are replaced, narrowed, expanded, or rejected.
- Why a new decision is needed now.
- Migration or compatibility consequences introduced by changing direction.

## Initial ADRs Versus Follow-Up ADRs

Initial ADRs establish a decision where no prior ADR governs the topic.

For initial ADRs:

- Document the current architecture baseline.
- Explain why the decision is needed now.
- Include the status quo as an option.
- Capture assumptions and constraints that shaped the first decision.
- Avoid predicting too many future decisions; keep the scope tight.
- Create naming and numbering consistent with repository conventions.

Follow-up ADRs change, clarify, supersede, reject, or extend a previous decision.

For follow-up ADRs:

- Reference every prior ADR materially affected.
- State whether the follow-up supersedes, amends, narrows, expands, or reaffirms each prior ADR.
- Preserve the original ADR unchanged.
- Explain the new evidence, requirement, incident, scale change, cost change, organizational change, or implementation discovery that invalidates or changes the prior rationale.
- Identify compatibility and migration implications.
- Make clear what future readers should do when the old and new ADRs appear to conflict.

## Recommended ADR Format

Follow the repository's existing template first. If none exists, use this structure:

```markdown
# ADR-0000: Short Decision Title

## Status

Proposed | Accepted | Rejected | Deprecated | Superseded by ADR-0000

## Date

YYYY-MM-DD

## Context

Describe the forces, requirements, constraints, current architecture, problem, and why a decision is needed.

## Decision Drivers

- Driver 1
- Driver 2
- Driver 3

## Considered Options

- Option A
- Option B
- Option C

## Decision

We will choose Option A.

## Rationale

Explain why the selected option best satisfies the decision drivers.

## Consequences

Positive:
- Consequence

Negative:
- Consequence

Neutral or operational:
- Consequence

## Alternatives Considered

### Option A: Name

Summary, benefits, costs, risks.

### Option B: Name

Summary, benefits, costs, risks, reason rejected.

## Follow-Ups

- Implementation tracking lives outside this ADR.
- Related ADRs: ADR-0000
```

If the project uses a leaner format, keep it lean but preserve the essential information: status, date, context, decision, options, rationale, and consequences.

## What To Include

Include:

- Title with stable ADR number and concise decision name.
- Status using the repository's vocabulary.
- Date of decision or proposal.
- Decision owner, approvers, or stakeholders if repository convention includes them.
- Context: current situation, problem, relevant requirements, constraints, and forces.
- Scope: what this ADR decides and what it does not decide.
- Decision drivers: criteria used to choose among options.
- Options considered, including status quo when valid.
- The selected decision in direct language.
- Rationale tied to drivers and evidence.
- Consequences: positive, negative, neutral, operational, and migration-related.
- Risks and mitigations when risk materially affects the decision.
- Security, privacy, compliance, reliability, performance, cost, and operability implications when relevant.
- Compatibility, migration, rollback, and deprecation implications when relevant.
- References to related ADRs, issues, pull requests, design docs, specs, incidents, benchmarks, or external standards.
- Explicit assumptions if facts are not fully known.
- Open questions only when the ADR is `Proposed`; accepted ADRs should not depend on unresolved questions unless the uncertainty is intentionally accepted.

## What Not To Include

Do not include:

- Full implementation plans, task lists, sprint plans, estimates, or assignees.
- Low-level code details unless they are essential to the architecture decision.
- Large diagrams, logs, benchmark tables, or research dumps. Link to supporting artifacts instead.
- Marketing language, advocacy, blame, or personal preference.
- Retrospective rewriting of why a prior decision was made.
- Unexplained acronyms or project-specific shorthand.
- Alternatives that were never realistic, except when documenting why a common suggestion is invalid.
- Secrets, credentials, private customer data, or sensitive operational details.
- Temporary discussion comments that will become stale.
- Requirements that belong in product specs rather than architecture rationale.
- Policy changes that should be documented in governance, security, or operations docs unless they directly drive the architecture decision.

## Writing Standards

- Use precise, active language: "We will..." rather than "It was decided..."
- Keep the decision section short and unambiguous.
- Keep context factual. Put judgment in rationale.
- Avoid over-claiming. Use "expected", "assumes", or "requires" where appropriate.
- Tie every major consequence to the selected decision.
- Make rejected options look credible enough that future readers understand the tradeoff.
- Include links instead of copying large supporting material.
- Prefer durable references. Avoid links to ephemeral chat messages unless no better source exists.
- Use repository terminology exactly: service names, module names, team names, environment names, and ADR numbering.
- Match the repository's ADR filename convention, such as `0005-use-postgresql.md` or `ADR-0005-use-postgresql.md`.

## Status Guidance

Use the repository's status vocabulary. If none exists:

- `Proposed`: Under review and not yet binding.
- `Accepted`: Approved and binding for future work.
- `Rejected`: Considered but not chosen.
- `Deprecated`: No longer recommended, but not necessarily replaced by a specific ADR.
- `Superseded`: Replaced by a later ADR. Prefer recording this in the new ADR or an index rather than editing the original accepted ADR.

If the user asks for a final ADR but approval has not occurred, mark it `Proposed` unless they explicitly state it is accepted or rejected.

## File And Numbering Workflow

1. Locate the repository's ADR directory and naming pattern.
2. Find the highest existing ADR number.
3. Create the next number without renumbering existing ADRs.
4. Use a short slug from the decision title.
5. Add or update the ADR index only if the repository already maintains one or the user requests one.
6. Do not delete, rename, renumber, or rewrite old ADRs unless explicitly instructed and consistent with immutability rules.

## Plan Mode Workflow

When OpenCode is operating in plan mode:

- Write new ADRs to the project-local `.opencode/plans` directory instead of the repository's canonical ADR directory.
- Create `.opencode/plans` if it does not exist.
- Follow the same naming, numbering, formatting, and quality conventions regardless of location.
- The ADRs remain fully structured and self-contained, but are staged for review before being committed to the canonical location.

When plan mode is lifted:

- Move the ADRs from `.opencode/plans` into the repository's canonical ADR directory.
- Preserve the original filenames and content.
- Update the ADR index if the repository maintains one.
- Verify that the ADR numbering sequence in the canonical directory remains consistent (no gaps or duplicates).

## Quality Checklist

Before delivering an ADR, verify:

- The ADR records exactly one architecture decision.
- The status is correct.
- The title is specific and decision-oriented.
- The context explains why the decision is needed now.
- Decision drivers are explicit.
- The selected decision is easy to find and hard to misread.
- Alternatives are realistic and compared fairly.
- Rejected options have clear rejection reasons.
- Consequences include costs, risks, and operational effects, not only benefits.
- Related ADRs are referenced.
- Any superseded or amended ADR is referenced from the new ADR.
- Accepted or rejected ADRs were not substantively modified.
- The ADR follows the repository's existing template and naming convention.
- Claims are supported by repository evidence, user-provided requirements, or clearly labeled assumptions.

## Agent Operating Procedure

When asked to write an ADR:

1. Determine whether OpenCode is in plan mode.
   - If in plan mode, write the ADR to `.opencode/plans`.
   - Otherwise, write to the repository's canonical ADR directory.
2. Inspect the repository for existing ADR conventions.
3. Research the affected architecture and code paths.
4. Identify whether the ADR is initial or follow-up.
5. Decide whether clarification is required. Ask only high-impact questions.
6. If proceeding with assumptions, state them in the ADR.
7. Draft the ADR using the repository template or the recommended format.
8. Ensure the ADR is atomic. Split or recommend splitting if needed.
9. Preserve previous accepted or rejected ADRs unchanged.
10. Create a new follow-up ADR for any change to a prior decision.
11. Run available formatting, linting, or documentation checks if the repository has them.
12. Report the file created, status, assumptions, and any unresolved questions.


