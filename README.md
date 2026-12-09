# Glosset

An open-source toolkit for vocabulary acquisition and language learning, designed for both modern and historical languages.

Glosset aims to combine contextual vocabulary learning, linguistic analysis and spaced repetition while keeping its components small, independent and reusable.

**Project status:** Early development. The features below are planned; this is not yet a ready-to-install Glosset release.

## Goals

- Independent vocabulary databases for multiple languages in a single Anki profile.
- A common interface to existing tokenizers and lemmatizers.
- One representative contextual flashcard per vocabulary item by default, with audio-first or text-first presentation.
- Automatic transition from bilingual to monolingual definitions as the learner's vocabulary grows.
- Eventually, an interactive reader that registers existing vocabulary knowledge and helps discover unfamiliar words without requiring a fixed introductory deck.
- Local-first operation and reusable tools for other developers.

## Components

| Component | Role |
| --- | --- |
| [AnkiMorphs fork](components/anki-morphs/) | Anki integration and vocabulary knowledge management |
| [lang-analyze](components/lang-analyze/) | Independent linguistic analysis library and CLI |

Glosset builds on [AnkiMorphs](https://github.com/mortii/anki-morphs) and existing NLP engines. It uses Anki's scheduler rather than implementing a new one.

## Development

This repository is the umbrella project. Its Git submodules identify the component revisions used together.

From an existing checkout:

```sh
git submodule update --init --recursive
code glosset.code-workspace
```

The VSCode command is optional. Consult the component documentation for environment setup and tests. Component installation and integration procedures are still being developed.

## Documentation

- [Architecture](ARCHITECTURE.md) — proposed design and component contracts.
- [Roadmap](ROADMAP.md) — milestones and acceptance criteria.
- [Agent instructions](AGENTS.md) — development rules for coding agents.

Contributions, linguistic test cases and backend investigations will be welcome as the project develops. Please discuss significant architectural changes before undertaking large refactors.

## Licensing

See the LICENSE file in this repository and the individual component licenses. The AnkiMorphs fork retains upstream licensing and attribution. NLP models, dictionaries and corpora may be subject to separate terms.
