---
name: sequence-diagram-doc
description: Create simplified sequence diagrams from real code flow in `sequencediagram.org` format. Use when the user asks to read a function, method, handler, service, or code path and turn it into a clear sequence diagram with meaningful participants, fail-fast flow, and business-friendly wording.
---

# Sequence Diagram Doc

Create `sequencediagram.org` sequence diagrams by reading actual code flow first, then simplifying it into a clear, readable interaction diagram.

## When to Use

Use this skill when the user asks to:

- read a function or method and explain its flow as a sequence diagram
- turn code logic into a `sequencediagram.org` diagram
- document a handler, service, controller, use case, or workflow from code
- map request/validation/service/persistence flow from a codebase
- create a simplified interaction diagram from implementation logic

This skill is language-agnostic. It can be used for Go, Java, JavaScript, TypeScript, Python, PHP, and other languages.

## Core Rules

- Read the real code first before drawing anything.
- Inspect important helper functions if they materially affect the flow.
- Keep the diagram simplified and readable.
- Do not mirror the code too literally.
- Use only meaningful participants that a reader can understand.
- Avoid technical-only participants unless they clearly act in the flow.
- Prefer responsibility-level participants over object/interface-level participants.
- Use fail-fast flow:
  - start from `Client` once
  - continue from the latest active participant
  - if a step fails, return to `Client` and stop
- Do not restart success paths from `Client`.
- Avoid UML `alt / else` blocks by default.
- Keep wording business-friendly, not overly implementation-heavy.

## Participant Selection

Prefer participants such as:

- `Client`
- `Handler` or `Controller`
- `Validation`
- external services such as `Payment Service`, `MDM Service`, `Auth Service`
- `Store`, `Repository`, or `Database`
- downstream systems such as cache, queue, or summary update service

Do not include participants like:

- framework context objects
- request binding objects
- validators/helpers that are only internal implementation details
- interfaces/types that are not meaningful actors to the reader

If multiple internal helpers belong to one understandable responsibility, merge them into one participant.

## Workflow

1. Identify the actual function or method the user wants.
2. Read the main function body fully.
3. Inspect helper functions that materially change the logic, branching, validation, persistence, or side effects.
4. Extract the real interaction flow.
5. Reduce technical noise:
   - merge overly detailed internal actors
   - remove unused participants
   - keep only meaningful interactions
6. Write the sequence in simplified fail-fast style.
7. Return a short preface, then the final `sequencediagram.org` text.

## Output Format

Before the final diagram, briefly state:

- function or method found
- important helper functions affecting the flow
- chosen participants

Then return the final sequence diagram in `sequencediagram.org` text format.

## Diagram Style Rules

- `Client` appears only once at the start of the main request flow.
- Success continues from the current participant.
- Failure returns to `Client`.
- Do not add fake “continue flow” lines from `Client`.
- Use notes for fail-fast behavior when helpful.
- Keep the diagram linear and easy to scan.
- Prefer short action labels.
- Do not add participants with no meaningful interactions.

## References

See:

- `references/style-guide.md` for diagram-writing rules and participant selection
- `references/examples.md` for example patterns across different code styles
- `references/checklist.md` for a final pre-output review checklist
