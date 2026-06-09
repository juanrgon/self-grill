<!--
Local copy adapted from Matt Pocock's grill-with-docs CONTEXT-FORMAT.md:
https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs/CONTEXT-FORMAT.md

This copy is stored with the skill so agents do not need network access. Path
conventions are adapted for this local skill: notes live under the `$root`
resolved in SKILL.md, not in the repository working tree.
-->

# CONTEXT.md Format

A `CONTEXT.md` file captures the domain language for one bounded context. It is not a spec, implementation plan, scratch pad, or changelog.

## Structure

```md
# {Context Name}

{One or two sentence description of what this context is and why it exists.}

## Language

**Order**:
{A one or two sentence description of the term}
_Avoid_: Purchase, transaction

**Invoice**:
A request for payment sent to a customer after delivery.
_Avoid_: Bill, payment request

**Customer**:
A person or organization that places orders.
_Avoid_: Client, buyer, account

## Relationships

- An **Order** produces one or more **Invoices**
- An **Invoice** belongs to exactly one **Customer**

## Example dialogue

> **Dev:** "When a **Customer** places an **Order**, do we create the **Invoice** immediately?"
> **Domain expert:** "No — an **Invoice** is only generated once a **Fulfillment** is confirmed."

## Flagged ambiguities

- "account" was used to mean both **Customer** and **User** — resolved: these are distinct concepts.
```

## Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and list the others as aliases to avoid.
- **Flag conflicts explicitly.** If a term is used ambiguously, call it out in "Flagged ambiguities" with a clear resolution.
- **Keep definitions tight.** One or two sentences max. Define what it is, not what it does.
- **Show relationships.** Use bold term names and express cardinality where obvious.
- **Only include terms specific to this project's context.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them extensively. Before adding a term, ask: is this a concept unique to this context, or a general programming concept? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to a single cohesive area, a flat list is fine.
- **Write an example dialogue.** A conversation between a dev and a domain expert that demonstrates how the terms interact naturally and clarifies boundaries between related concepts.
- **Avoid implementation details.** Mention domain concepts and relationships, not package names, database schemas, endpoint names, feature flags, queue names, or code paths unless they are themselves domain language.

## Single vs multi-context notes roots

**Single context (most repos):** One `CONTEXT.md` under the notes root resolved by `SKILL.md`:

```text
$root/
├── CONTEXT.md
└── adr/
```

**Multiple contexts:** A `CONTEXT-MAP.md` under `$root` lists the contexts, where they live under `$root`, and how they relate to each other:

```md
# Context Map

## Contexts

- [Ordering](./ordering/CONTEXT.md) — receives and tracks customer orders
- [Billing](./billing/CONTEXT.md) — generates invoices and processes payments
- [Fulfillment](./fulfillment/CONTEXT.md) — manages warehouse picking and shipping

## Relationships

- **Ordering → Fulfillment**: Ordering emits `OrderPlaced` events; Fulfillment consumes them to start picking
- **Fulfillment → Billing**: Fulfillment emits `ShipmentDispatched` events; Billing consumes them to generate invoices
- **Ordering ↔ Billing**: Shared types for `CustomerId` and `Money`
```

The skill infers which structure applies:

- If `$root/CONTEXT-MAP.md` exists, read it to find contexts.
- If only `$root/CONTEXT.md` exists, use the single context.
- If neither exists, create `$root/CONTEXT.md` lazily when the first term is resolved.

When multiple contexts exist, infer which one the current topic relates to. If unclear, ask.
