# self-grill

An agent skill that stress-tests a plan and decides the answers itself.

`self-grill` walks the design tree, inspects the codebase and existing domain notes, tests decisions against concrete scenarios, and chooses an evidence-backed direction. It consults a stronger advisor or reviewer model on difficult calls when one is available. It only stops to ask the user when the answer depends on external facts or product intent.

It also maintains out-of-repo `CONTEXT.md` notes and lightweight ADRs as decisions crystallise.

## Install

Clone the repository into your agent's skills directory:

```bash
git clone https://github.com/juanrgon/self-grill ~/.agents/skills/self-grill
```

Restart your agent session after installing it.

## Use

Invoke `/self-grill` with a plan you want the model to stress-test. In pi, invoke `/skill:self-grill`.

The skill resolves and documents the plan. It does not begin implementation unless the request separately asks for it.

## Notes

- Project context notes and ADRs are stored under `~/.agent-notes/`, outside the repository being reviewed.
- Advisor escalation is described generically so the skill remains portable across agents. If no advisor capability exists, the model performs a separate adversarial review pass itself.

## Attribution

This skill is an autonomous counterpart to Matt Pocock's [`grill-with-docs`](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) skill. The context and ADR format documents are adapted from that project.

Licensed under the MIT License.
