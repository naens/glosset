# AGENTS.md

## Project purpose

Glosset is a modular, open-source toolkit for vocabulary acquisition and language learning, supporting both modern and historical languages.

The project initially consists of:

- `components/anki-morphs`: a fork of AnkiMorphs.
- `components/lang-analyze`: an independent linguistic analysis library and CLI.

## Architectural principles

- Prefer small, composable components.
- Keep linguistic analysis independent of Anki and learner knowledge.
- Maintain separate vocabulary databases for independent language workspaces.
- Reuse existing linguistic engines instead of implementing new ones.
- Preserve upstream AnkiMorphs behaviour wherever possible.
- Prefer local and offline operation.
- Avoid speculative abstractions and premature feature development.

## Learning methodology

- Use one representative sentence card per vocabulary item by default.
- Track vocabulary primarily by lemma.
- Support audio-first and text-first presentation.
- Do not introduce additional scheduling algorithms.
- Native definitions may replace English definitions when all required vocabulary is known.
- Definition vocabulary must never contribute to known vocabulary or sentence prioritization.
- Vocabulary knowledge must not depend on the existence of an Anki card.

## Data integrity

- Never destroy or overwrite irreplaceable user data during recalculation.
- Preserve existing Anki card IDs, review history and scheduling information.
- Treat linguistic analysis caches as regenerable data.
- Require explicit workspace selection for vocabulary operations.
- Maintain strict isolation between workspaces.

## Development workflow

- Inspect the existing implementation before proposing changes.
- Follow the current task's scope.
- Prefer small, reviewable patches.
- Do not perform unrelated refactoring.
- Add regression tests for changed behaviour.
- Run relevant tests and report their results.
- Report uncertainties, failed tests and unverified assumptions.
- Do not commit or push changes unless explicitly requested.
- Follow component-specific development instructions.

## Documentation

- Update documentation when public behaviour or interfaces change.
- Record significant architectural decisions in `docs/decisions/`.
- Distinguish implemented functionality from planned functionality.
- Document dependencies and licensing requirements.

## Current development priorities

1. Investigate the existing AnkiMorphs architecture.
2. Establish a reproducible development environment.
3. Prototype the minimal `lang-analyze` interface.
4. Implement independent AnkiMorphs workspaces.

Do not implement the text reader, LLM integration, speech processing or advanced grammar tools unless the current task explicitly requires them.

## Project documentation

Before undertaking a development task:

- Read `ARCHITECTURE.md` to understand the component boundaries, architectural contracts and data ownership.
- Read `ROADMAP.md` to identify the current development milestone and its completion criteria.
- Consult relevant architecture decision records in `docs/decisions/`, when available.
- Follow component-specific `AGENTS.md` files when working within a component.

Treat the architecture document as the intended design, not as a description of already implemented functionality.

If source-code investigation reveals a conflict with the proposed architecture, report the discrepancy and propose a resolution rather than silently changing the design.

Update roadmap checkboxes only when the corresponding functionality has been implemented and verified.
