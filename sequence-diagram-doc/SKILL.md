---
name: sequence-diagram-doc
description: Create readable `sequencediagram.org` diagrams from real code flow. Use when the user asks to explain a function, handler, endpoint, service, or workflow as a sequence diagram that technical and non-technical readers can follow.
---

# Sequence Diagram Doc

Create `sequencediagram.org` sequence diagrams by reading the real code first, then simplifying it into a clear, readable flow.

## Goal

The goal is not to mirror the code line by line.

The goal is to help the reader understand the full flow of the function, method, handler, or endpoint, including:

- what starts the flow
- what validation or checks happen
- what important data lookups happen
- what meaningful decisions happen
- what external or persistent interactions happen
- what side effects happen
- what success or failure outcomes matter

The output should be readable by both:

- technical readers who want accuracy
- non-technical readers who want a clear story

## When to Use

Use this skill when the user asks to:

- explain a function or method as a sequence diagram
- document an endpoint or handler flow
- map controller, service, repository, or workflow logic
- turn implementation logic into `sequencediagram.org`
- understand the end-to-end flow of a request or process

This skill is language-agnostic and should work across any repository.

## Core Rules

- Read the real code first.
- Read important helper functions if they materially affect the flow.
- Show the full meaningful flow of the function or endpoint.
- Keep the diagram simplified, but do not hide important stages.
- Prefer readability over literal code structure.
- Prefer plain-English action labels.
- Prefer meaningful participants that a normal reader can recognize.
- Keep the diagram useful to both technical and non-technical readers.
- Use fail-fast flow where practical:
  - start from `Client` once
  - continue from the latest active participant
  - return failures to `Client`
- Avoid `alt / else` by default unless branching is central to understanding.
- Avoid low-level implementation noise unless it changes the story.

## What Readable Means

Readable means:

- a person can scan the diagram top to bottom and understand the process
- participant names are understandable
- line labels are short and human-friendly
- the flow feels like a story, not a stack trace
- important failures are visible
- the abstraction level stays consistent

If two outputs are both correct, prefer the one that is easier to explain aloud to another person.

## Participant Selection

Prefer participants such as:

- `Client`
- `Handler`
- `Controller`
- `Validation`
- `Auth`
- `Service`
- `Store`
- `Repository`
- `Database`
- `Cache`
- `Queue`
- `External Service`

Do not include participants like:

- framework context objects
- request DTOs
- response DTOs
- tiny helpers with no meaningful actor role
- internal utility functions unless they materially affect the story

If many helpers belong to one understandable responsibility, merge them into one participant.

## Simplification Rules

Keep these:

- validation
- authentication or authorization checks
- ownership checks
- important data loads
- important grouping or decision points
- external calls
- persistence and status updates
- meaningful background jobs if they matter to the outcome
- final success and failure outcomes

Usually omit these:

- local variable setup
- formatting helpers
- tiny conversions
- cache writes that are not important to the reader
- repeated loops unless they change understanding
- helper nesting that does not change the story

## Naming Rules

- Prefer names a reader can understand immediately.
- Prefer responsibility-level participants over implementation-level names.
- If the real code name is readable and meaningful, it may be used.
- If the real code name is too internal or cryptic, replace it with a clearer responsibility name.
- Keep naming consistent across the whole diagram.

Good examples:

- `Validation`
- `Order Store`
- `Repository`
- `Database`
- `External Service`
- `Queue`

Avoid vague or noisy names that do not help the reader.

## Workflow

1. Identify the function, method, handler, or endpoint.
2. Read the full main function body.
3. Read helpers that materially affect:
   - validation
   - branching
   - lookup
   - persistence
   - external calls
   - side effects
4. Extract the real flow.
5. Reduce technical noise.
6. Keep only meaningful participants and steps.
7. Write the diagram as a readable end-to-end story.
8. Return a short preface, then the final `sequencediagram.org` diagram.

## Output Format

Before the diagram, briefly state:

- function or method found
- important helper functions affecting the flow
- chosen participants

Then return one fenced `text` code block containing the final `sequencediagram.org` diagram.

## Diagram Style Rules

- Start with a `title`.
- `Client` appears once at the start of the request flow.
- Continue success flow from the current participant.
- Failures should return to `Client`.
- Prefer short action lines.
- Prefer one meaningful step per line.
- Keep the flow linear and easy to scan.
- Use notes only when they improve understanding.
- Do not add participants with no meaningful interactions.
- Do not make the diagram look like a line-by-line rewrite of the code.

## Preferred Writing Style

Prefer lines like:

- `Bind and validate payload`
- `Load records`
- `Check eligibility`
- `Fetch required data`
- `Call external service`
- `Save updates`
- `Publish event`
- `Return success`

Avoid lines that feel too code-shaped or too internal.

## Final Check

Before returning the answer, confirm:

- the target function was read
- important helpers were inspected
- the full meaningful flow is present
- the diagram is readable for both technical and non-technical readers
- the participant names are understandable
- the diagram is simplified but still faithful
- the wording is plain and clear
- the output is valid `sequencediagram.org` text
