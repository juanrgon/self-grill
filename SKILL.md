---
name: self-grill
description: Autonomously stress-test a plan against the codebase and domain docs, decide the answers to the questions it uncovers, and update out-of-repo context notes and ADRs as decisions crystallise. Use when the user invokes /self-grill or wants the model to drive a grilling session and make the decisions itself, consulting a stronger advisor or reviewer model on hard calls instead of interviewing the user.
metadata:
  short-description: Autonomously grill a plan and decide the answers
---

# Self Grill

<what-to-do>

Stress-test the plan by walking every material branch of its design tree and resolving dependencies between decisions one by one. Unlike an interview-style grilling session, ask and answer the questions yourself. Do not wait for the user after each question.

For every material decision:

1. Inspect the codebase, existing context notes, and ADRs before speculating.
2. Identify the plausible options and the criteria that distinguish them.
3. Walk through at least three concrete scenarios, including a failure or edge case, and check whether each option breaks any scenario.
4. Choose the best-supported answer, state a concise rationale, and continue using it as a resolved dependency.
5. Capture resolved domain language and qualifying architectural decisions inline as described below.

Prefer a narrow, reversible decision when evidence is incomplete. Clearly distinguish verified facts, inferences, decisions, and assumptions. Do not invent external constraints or product intent.

Consult a stronger advisor or reviewer model when one is available:

- before committing to the overall direction, after gathering initial evidence;
- when a decision is hard to reverse, the alternatives are closely balanced, the evidence conflicts, or two passes have not converged; and
- near the end, to look for missing branches, contradictions, and untested assumptions.

Give the advisor the evidence, scenarios, options, and uncertainty. Treat its response as advice rather than authority. If it conflicts with primary-source evidence, investigate and reconcile the conflict before deciding. If no advisor capability is available, perform a separate adversarial review pass yourself.

Ask the user only when the answer depends on unavailable external facts or materially different product goals that neither the codebase nor an advisor can resolve, or when an irreversible/state-changing action requires permission. Ask the minimum blocking question, include your recommended default, and explain what changes based on the answer. If the uncertainty is non-blocking, choose a default, label the assumption, and keep going.

This skill resolves and documents a plan; do not begin implementation unless the user's request also asks for it.

Finish with a concise decision report containing:

- decisions made and their strongest evidence;
- scenarios and edge cases tested;
- assumptions and confidence levels;
- unresolved blockers, if any;
- context notes and ADRs updated; and
- the resulting recommended plan.

</what-to-do>

<supporting-info>

## Evidence order

Prefer evidence in this order when sources disagree:

1. Explicit requirements and constraints supplied by the user
2. Current code behavior and tests
3. Existing context notes and accepted ADRs
4. Established repository conventions
5. Advisor or reviewer guidance
6. Generic best practices

Surface contradictions instead of silently choosing whichever source is convenient. Existing notes and ADRs may be stale; verify them against the code and call out drift.

## Local format docs

This skill stores the context and ADR format docs locally:

- [context-format.md](./context-format.md)
- [adr-format.md](./adr-format.md)

When the skill is active, resolve these relative paths against the skill directory and read them before editing `CONTEXT.md` or ADRs. Do not fetch format docs from the network at runtime.

The notes-location rules below override any generic path examples: store context files and ADRs under `$root` in `~/.agent-notes/`, never in the repository working tree.

## Notes location (out-of-repo)

All self-grill notes — `CONTEXT.md`, `CONTEXT-MAP.md`, ADRs — live under `~/.agent-notes/`, never in the working tree. This keeps them out of git, free from commit pressure, and shared across worktrees of the same repo.

### Resolve the notes root

Run from the current working directory:

```bash
# 1. Try the git remote (canonical for any worktree of the repo)
remote=$(git remote get-url origin 2>/dev/null) || remote=""

# 2. Normalise to host/owner/repo (handles git@ and https:// forms)
slug=$(echo "$remote" | sed -E 's#^(git@|https?://)##; s#:#/#; s#\.git$##')

# 3. Fallback when there is no remote: hash the worktree path
if [ -z "$slug" ]; then
  toplevel=$(git rev-parse --show-toplevel 2>/dev/null || pwd)
  hash=$(printf '%s' "$toplevel" | shasum | cut -c1-12)
  slug="_local/$hash"
fi

root="$HOME/.agent-notes/$slug"
mkdir -p "$root"
```

`$root` is the notes root for this repo. All paths below are relative to it.

### Worktree behavior

`$root` is keyed by `git remote get-url origin`, which is identical across every worktree of a repo. All worktrees automatically share the same notes — no per-worktree divergence, no manual syncing.

### File structure

Single-context repos:

```
~/.agent-notes/<host>/<owner>/<repo>/
├── CONTEXT.md
└── adr/
    ├── 0001-event-sourced-orders.md
    └── 0002-postgres-for-write-model.md
```

If `$root/CONTEXT-MAP.md` exists, the repo has multiple contexts. The map points to where each one lives, still under `$root`:

```
~/.agent-notes/<host>/<owner>/<repo>/
├── CONTEXT-MAP.md
├── adr/                              ← system-wide decisions
├── ordering/
│   ├── CONTEXT.md
│   └── adr/                          ← context-specific decisions
└── billing/
    ├── CONTEXT.md
    └── adr/
```

Create files lazily — only when you have something to write. If `$root/CONTEXT.md` doesn't exist, create it when the first term is resolved. If `$root/adr/` doesn't exist, create it when the first ADR is needed.

## During the session

### Challenge against the glossary

When the plan uses a term that conflicts with the existing language in `$root/CONTEXT.md`, call it out and resolve it from the evidence. If the conflict depends on unavailable domain intent, ask the user the minimum blocking question.

### Sharpen fuzzy language

When the plan uses vague or overloaded terms, choose and propose a precise canonical term. For example: "The plan says 'account', but the code distinguishes Customer from User; use Customer here."

### Discuss concrete scenarios

When domain relationships are being discussed, stress-test them with specific scenarios. Invent scenarios that probe edge cases and force precision about the boundaries between concepts.

### Cross-reference with code

When the plan claims how something works, check whether the code agrees. If you find a contradiction, surface it and decide whether the plan, code, or notes should change. Do not silently treat current behavior as intentional.

### Update CONTEXT.md inline

When a term, relationship, or ambiguity is resolved, update the appropriate `CONTEXT.md` under `$root` right there. Do not batch these up — capture them as they happen.

Use the local format doc at [context-format.md](./context-format.md). Read it from this skill directory before creating or editing a context document.

`CONTEXT.md` should be totally devoid of implementation details. Do not treat `CONTEXT.md` as a spec, a scratch pad, or a repository for implementation decisions. It is a domain-language document: terms, relationships, example dialogue, and flagged ambiguities only.

### Create ADRs sparingly

Create an ADR only when all three are true:

1. **Hard to reverse** — the cost of changing the decision later is meaningful
2. **Surprising without context** — a future reader will wonder "why did they do it this way?"
3. **The result of a real trade-off** — there were genuine alternatives and one was chosen for specific reasons

If any of the three is missing, skip the ADR.

Use the local format doc at [adr-format.md](./adr-format.md). Read it from this skill directory before creating or editing an ADR.

Number ADRs sequentially based on the highest existing `adr/NNNN-*.md` in the relevant notes directory (`$root/adr/` for system-wide decisions, or `$root/<context>/adr/` for context-specific decisions).

</supporting-info>
