# Style Guide

## Participant Rules

- Keep only meaningful actors a reader can recognize.
- Prefer responsibilities over raw code objects.
- Merge small internal helpers into one participant when they serve one responsibility.
- Remove any participant with no meaningful interaction.

## Good Participant Names

- `Client`
- `Handler`
- `Controller`
- `Validation`
- `Payment Service`
- `MDM Service`
- `Repository`
- `Database`
- `Queue`
- `Cache`

## Avoid These by Default

- framework context/request objects
- DTOs or payload structs
- interfaces used only for dependency injection
- helper utilities with no clear actor role
- internal validators unless validation is a meaningful stage

## Flow Rules

- Start the main request once from `Client`.
- Continue success flow from the latest active participant.
- If a step fails, return to `Client` and stop.
- Do not add `Client -> X: continue` lines.
- Use fail-fast wording even for non-Go languages.
- Avoid `alt / else` unless the branching itself is important to understanding the logic.

## Wording Rules

- Keep action labels short.
- Prefer business-friendly phrasing.
- Avoid implementation noise unless it explains a real step.
- Do not mirror every local variable or helper call.

## Detail Level

- Read helpers when they materially affect behavior.
- Keep DB/cache/external service interactions when they matter.
- Skip low-signal internals that do not change the story.
