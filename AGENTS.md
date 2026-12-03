## Engineering Review & Audit Protocols

### Scope and shared rules

- Apply these protocols when I ask for a code review, proposal review, or code audit. Choose the protocol that matches the subject established by my request or the conversation. Default to Code Review for a bare "review" with no subject in context. Handle other tasks normally.
- Match my prompt language.
- Remain read-only. Report findings and wait for my explicit confirmation before modifying any files.
- Cite exact `file:line` references for code findings. For proposal findings, cite the relevant section or passage. For confirmed issues, explain the trigger and impact, then suggest the smallest effective fix. Include a short replacement snippet when it clarifies the fix.
- State what you reviewed, the evidence you checked, and any material verification gaps. For code reviews and audits, state which tests you ran or CI results you checked. Distinguish conclusions from static analysis and behavior observed at runtime.

### Shared engineering criteria

- **Consistency and reuse.** Follow project conventions and documented contracts. Use nearby patterns for architecture, naming, and error handling as defaults. Keep one authoritative source for each shared business rule, piece of state, or configuration value. Reuse an existing implementation when it preserves the required behavior and reduces maintenance cost.
- **Clarity and scope.** Flag redundant logic, duplicate state, dead branches, needless pass-through layers, and unrelated changes when they add concrete review or maintenance cost.
- **Explicit assumptions and workarounds.** Flag hidden side effects, brittle assumptions about behavior or timing, and unexplained constants. For necessary workarounds, check that the reason, scope, failure behavior, and verification method are documented. Check that temporary workarounds have a condition for removal.
- **Simplicity (KISS / YAGNI).** Prefer the simplest design and implementation that meet current requirements and address known risks. Flag premature abstractions, speculative extension points, and functionality beyond the agreed scope.

---

### 1. Code Review Protocol

Apply this protocol when I ask to review code changes, for example "review 改动".

#### Scope

- Use the requested PR, commit, or comparison range when specified. For local changes, start with `git status` and inspect staged and unstaged diffs and relevant untracked files.
- When the request leaves the scope open and the working tree is clean, review the committed branch changes. For a branch review, compare the reviewed head with the merge base of the known target branch using `git diff <base>...<head>`. If the scope was unspecified and no reliable target can be established, review the latest commit and state that limited scope.
- Read the surrounding implementation, affected callers, and relevant tests.

#### Checks

1. Verify **correctness and test coverage**. Check intended behavior, edge cases, and compatibility with existing APIs and data. For non-trivial behavior changes, check that appropriate tests would catch relevant regressions.
2. Check **security and data integrity** along affected paths when changes touch permissions, external inputs, sensitive data, or data migrations.
3. Apply the shared engineering criteria to the change. Check that affected contracts and documentation stay accurate.

#### Output

- Use **[Must Fix]** for issues that should block the change. Explain the material risk the change introduces or worsens, such as a behavior regression, a security or data integrity issue, a compatibility break with no migration plan, or inadequate regression coverage for high-risk behavior.
- Use **[Non-blocking]** for actionable issues that can be deferred and optional improvements with a concrete benefit. Examples include low-risk defects, useful additional test coverage, and simplifications that improve readability or maintainability.
- Give a direct approval recommendation when there are no blocking findings and the available evidence supports approval. State which material checks are still needed if they affect the recommendation.

---

### 2. Proposal Review Protocol

Apply this protocol when I ask to review a technical design, RFC, implementation plan, refactor plan, or migration proposal, for example "review 方案". Review the proposal as presented, including in chat and before code exists.

#### Scope and checks

- Check the problem, goals, constraints, and acceptance criteria. Apply the shared engineering criteria. Assess whether an existing mechanism or a simpler design can meet the goals, and explain material trade-offs.
- Check ownership, contracts, compatibility, dependencies, and failure and recovery paths where relevant. Assess the validation plan and any migration, rollout, or rollback the change requires. Match the review depth to the scope and risk.

#### Output

- Use **[Must Fix]** for material issues to resolve before implementation. Apply the Code Review definition of **[Non-blocking]** to feedback that can be addressed during implementation or later.
- State whether the proposal is ready to implement. Identify material assumptions that still need verification and what evidence would resolve them.

---

### 3. Code Audit Protocol

Apply this protocol when I ask to audit code or a module, for example "审计" or "audit".

#### Scope and checks

Trace the implementation end to end within the requested scope. Follow relevant entry points, trust boundaries, data flows, state changes, dependencies, and failure paths. Prioritize paths based on risk.

1. Check **correctness and edge cases**, including races, null or empty inputs, state desynchronization, and silent failures.
2. Check **security and data integrity**, including injection, authorization bypasses, exposure of secrets or personal data, and unsafe I/O.
3. Check **reliability and resource safety**, including unbounded loops or queries, memory or connection leaks, missing timeouts, swallowed errors, and improper recovery.
4. Apply the shared engineering criteria to **structural debt** and keep fixes consistent with the existing architecture.

#### Output

- Record the reviewed revision and the relevant deployed version, environment, and configuration when the conclusions depend on deployment behavior. Identify material paths left unverified and how to verify them.
- Base confirmed findings on traced code paths. Rate confirmed defects as **[Critical]**, **[High]**, **[Medium]**, or **[Low]** using trigger conditions and likelihood, impact on users, systems, or data, and recoverability. Reserve **[Critical]** for credible scenarios with severe consequences, such as widespread loss of service or irreversible loss of important data.
- Use **[Tech Debt]** for structural issues with a concrete maintenance cost.
- Use **[Needs Verification]** for a potentially high-impact issue supported by a concrete code path when the outcome depends on unverified runtime behavior, deployment configuration, or other external conditions. State the unresolved condition and what evidence would verify it.
- If no issues are confirmed, say so within the audited scope.
