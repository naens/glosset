# Glosset — Architecture

**Status:** Proposed initial design (pre-implementation)

This document describes intended architecture, not implemented functionality. Decisions established through project discussions are recorded here; implementation details must be validated against the existing AnkiMorphs code and NLP backends. Significant changes should be documented in architecture decision records (ADRs).

## 1. Purpose and scope

Glosset is a local-first, open-source toolkit for vocabulary acquisition in modern and historical languages. It combines contextual vocabulary learning, linguistic analysis, spaced repetition and, eventually, interactive reading and listening.

The initial product extends AnkiMorphs rather than replacing Anki. It delegates linguistic analysis to existing engines and uses Anki's scheduler. It does not aim to implement a grammar tutor, dictionary, pronunciation evaluator, speech recognizer or new scheduling algorithm.

### Learning principles

- Prefer one representative contextual card per vocabulary item, normally a lemma. Allow manual exceptions for distinct meanings, homonyms and multiword expressions; do not automatically delete duplicate cards.
- Prefer audio-first presentation for spoken-language learning and text-first presentation for historical-language reading. Neither mode is mandatory for a language.
- Use target-language definitions when their vocabulary is known; otherwise use a bridge-language explanation (English initially).
- Vocabulary knowledge represents what a learner knows, not merely what has been reviewed in Anki. External classification must be supported.
- Keep grammar study and detailed morphological lookup independent of the vocabulary acquisition workflow.

## 2. Repository and component boundaries

```text
glosset/                         # umbrella repository
  AGENTS.md
  ARCHITECTURE.md
  ROADMAP.md
  README.md
  glosset.code-workspace
  components/
    anki-morphs/                 # Git submodule; existing fork
    lang-analyze/                # Git submodule; independent package
  docs/decisions/                # as decisions are recorded
  tests/integration/             # when cross-component tests exist
```

The umbrella repository owns project-wide documentation, integration tests and tested component revisions. Each component owns its implementation, tests, packaging and component-specific documentation. Submodule revisions must point to publicly accessible commits. Distribution should use versioned packages or add-on bundles rather than requiring users to understand submodules.

| Component | Responsibility | Must not own |
| --- | --- | --- |
| lang-analyze | Text segmentation, lemmatization, normalization and backend adaptation | Learner state, Anki, card scheduling |
| AnkiMorphs fork | Workspaces, vocabulary knowledge, prioritization, definition selection | New NLP engines or scheduling algorithms |
| Anki | Notes, cards, media, review history, scheduling and ordinary synchronization | External analyzer installation or arbitrary add-on database synchronization |
| Reference templates | Presentation of audio, text and definitions | Vocabulary database queries |
| Future reader | Import and render text; classify vocabulary; collect mining candidates | Private SQL schema or scheduling logic |

Dependencies flow from consumers toward linguistic analysis, never in the opposite direction. The future reader is not an initial component. Do not create additional repositories until justified by working code.

```mermaid
flowchart TD
  A[Anki reviewer and note collection] --> M[AnkiMorphs fork]
  R[Future reader] -.-> V[Vocabulary access interface]
  M --> V
  V --> D1[(Workspace A SQLite)]
  V --> D2[(Workspace B SQLite)]
  M --> L[lang-analyze]
  R -.-> L
  L --> S[spaCy / greCy]
  L --> O[Other configured NLP engines]
```

## 3. Linguistic analysis contract

`lang-analyze` is independently installable and usable as a Python library and CLI. Its minimal proposed public representation is:

```python
from dataclasses import dataclass
from typing import Protocol

@dataclass(frozen=True)
class Token:
    surface: str
    lemma: str
    start: int | None = None
    end: int | None = None

class Analyzer(Protocol):
    def analyze(self, text: str) -> list[Token]: ...
```

The offsets, when present, are half-open Python string indices into the original input, not UTF-8 byte positions or indices into normalized text. The backend must document handling of contractions, multiword tokens and unavailable spans. Consumers must not assume every token has a unique, non-overlapping span. Missing or failed analyses must not be silently treated as known vocabulary.

The public API remains independent of AnkiMorphs' `Morpheme` objects. A thin adapter maps tokens to upstream lemma and inflection fields. Batch processing should reuse initialized models and preserve association with input items. Exact batch signatures and error types remain open until prototyping.

Initial backends: spaCy for Modern Greek and a compatible Ancient Greek model (greCy or OdyCy); Stanza for Bulgarian next. Dilemma is a candidate for historical Greek evaluation. Existing MeCab and Jieba integrations in AnkiMorphs remain available; additional lang-analyze adapters are demand-driven. Do not combine several analyzers on every input by default.

Proposed CLI:

```sh
lang-analyze --lang grc --format json < text.txt
lang-analyze --lang el --format tsv < text.txt
lang-analyze --lang bg --format lemma < text.txt
```

CLI data goes to stdout, diagnostics to stderr, failures use nonzero exit status. Configuration chooses backend and model. Keep heavyweight dependencies optional. Investigate isolated persistent workers if direct imports into Anki's runtime are incompatible; do not spawn a model-loading process for every sentence. No network service is required initially.

### Normalization and cache identity

Preserve original text and use Unicode NFC for canonical comparison where appropriate. Preserve accents and breathing marks; do not apply indiscriminate case folding or diacritic removal. Language-specific normalization must be documented and consistent across analysis, vocabulary imports and definitions. Cache identity must include input, backend/model versions and relevant analysis/normalization settings. A model change must invalidate affected derived analyses without discarding manual vocabulary knowledge.

## 4. Workspaces and vocabulary state

A workspace is an independent vocabulary learning context with a stable ID, language code, analyzer configuration and database path. Multiple workspaces may use the same language or analyzer (e.g. Attic and Koine). Different workspaces must not share vocabulary state implicitly.

Each workspace has a distinct SQLite database. Preserve existing AnkiMorphs schemas and logic wherever practical. Actual storage paths, schema changes and migrations are subject to the upstream audit. A note may contribute to only one workspace initially; conflicting note filters must be detected rather than silently resolved. All database consumers, including Recalc, readability analysis, imports, exports and caches, must be workspace-aware.

### Vocabulary access

Expose a small internal interface independent of SQL and GUI details. Illustrative operations:

```python
vocabulary.is_known(lemma)
vocabulary.get_known_lemmas()
vocabulary.mark_known(lemma)
vocabulary.mark_unknown(lemma)
vocabulary.mark_many_known(lemmas)
```

Each instance is bound to a workspace. The reader needs three distinguishable states: unclassified, explicitly unknown and known. The initial effective learning model can remain binary (known versus not known), while preserving explicit classification separately from absence of evidence.

Knowledge may originate in Anki review history, manual classification, reading sessions or imported vocabulary. Reuse upstream known-morph import mechanisms if sufficient. Explicit classifications must survive Recalc even when no corresponding Anki card exists. Determine and test precedence between explicit unknown corrections, imported knowledge and review-derived knowledge before allowing external writes. Avoid adding separate modality mastery scores in the first version.

Initially the vocabulary interface lives within the fork. Extract a standalone library only when a second consumer makes it worthwhile. External applications must not depend on private tables or write around the access layer.

## 5. Notes and presentation

Provide optional reference note types, not mandatory replacements for users' existing notes. Proposed fields:

| Field | Role |
| --- | --- |
| Expression | Target vocabulary item |
| Sentence | Example text or audio transcription used for analysis |
| Audio | Optional recording |
| EnglishDefinition | Initial bridge-language explanation |
| NativeDefinition | Target-language explanation of the intended sense |
| ActiveDefinition | Generated presentation field |
| Presentation | Optional mode override |
| Source / Notes | Optional provenance and learner notes |

One scheduled card per note in the reference templates. The workspace supplies a default presentation (audio, text, or both); a note can override it. The hidden transcription remains available for linguistic analysis even in audio-only presentation. Missing audio must fall back to usable text. Adding audio later must preserve note/card identity and review history. Definitions can remain textual; multiple audio variants and pronunciation metadata are optional later enhancements.

Lemma-based vocabulary tracking does not guarantee one card per word. Duplicate target warnings and mining selection are separate features. Retain upstream sentence prioritization semantics initially and investigate how target expression and contextual vocabulary interact with known-word calculation.

## 6. Adaptive definitions

After Recalc establishes effective known vocabulary for a workspace:

1. Analyze the native definition using the workspace's analyzer and consistent normalization.
2. Obtain its required lemmas, reusing cached analysis where valid.
3. If analysis is successful, the definition is nonempty and all required lemmas are known, select the native definition; otherwise select the bridge-language explanation.
4. Update the generated field only if its value changes, through Anki's supported collection APIs.

Definition text is strictly a consumer of vocabulary knowledge. It must never contribute to known-word calculation or sentence prioritization. Empty definitions, unresolved analyses and failures must not accidentally unlock a definition. Keep the original bilingual explanation available as a hint even after unlocking. Provide an opt-out. The initial proposed policy is reversible on subsequent Recalc if required vocabulary becomes unknown.

Card HTML reads the generated field; it does not query SQLite. The selected field synchronizes through ordinary Anki synchronization, allowing mobile review without the desktop add-on. Results can remain stale until the next successful desktop Recalc and sync.

Generation of native definitions is separate from selection. Initially users can supply definitions manually or obtain them from external tools. Later generation may use LLMs constrained by context, common vocabulary and historical variety. Known lemmas do not guarantee grammatical or semantic comprehension. Generated definitions require appropriate quality checks, especially in historical languages.

## 7. Future interactive reader

The reader provides vocabulary discovery without requiring an introductory flashcard deck. A learner with existing knowledge imports a suitable text, marks unfamiliar items unknown, then explicitly finishes a reading session. Remaining unclassified words in the confirmed reading scope become known; existing explicitly unknown words remain unknown. Merely opening, closing or skipping text must not mark vocabulary known.

Use token offsets to render the original text without altering whitespace or punctuation. Provide a completion preview, reversible bulk classifications and transaction-safe updates. Persist progress and support partial reading scopes. Record classification provenance sufficiently to undo a session without undoing unrelated subsequent changes. Prefer candidate sentences over automatic card creation; later mining can select one suitable card per target.

For audio-first languages, written recognition is not equivalent to listening recognition. The reader should make this limitation clear. Later synchronized audio/transcript input or an explicit listening-based classification workflow can address it without requiring multiple learning scores now.

The reader depends on working analysis and vocabulary interfaces. No GUI framework, document library, HTTP service or reader repository is selected yet.

## 8. Data integrity, synchronization and failure handling

Authoritative data: Anki notes, original text/media, card IDs, review history, user classifications, imported knowledge, corrections and workspace configuration. Derived data: token caches, reconstructed vocabulary indexes, coverage statistics, selected definitions and priorities. Derived data may be rebuilt; authoritative data must be preserved and backed up.

Do not assume AnkiWeb synchronizes arbitrary add-on SQLite files or configuration. The initial deployment performs analysis and Recalc on desktop and reviews generated cards on desktop/mobile. Provide export/import of essential workspace data before public release. Investigate concurrency and SQLite transaction boundaries before enabling independent reader writes; avoid simultaneous unsafe mutation. Interrupted operations must fail safely and be recoverable. Use Anki's supported collection APIs and respect its threading requirements.

Migration from an upstream mixed database must not copy all known vocabulary into every language. Preserve card IDs and review history, back up configuration/databases, reconstruct workspace state from assigned notes where possible and require explicit assignment of ambiguous imported vocabulary. Test migration on disposable collections before real data.

## 9. Engineering and distribution

- Preserve upstream tests, tooling and packaging where feasible. Establish baseline results before refactoring.
- Unit-test pure logic with fake analyzers; use pinned real models and verified fixtures for integration tests. Keep large model downloads out of ordinary unit-test runs.
- Test canonical Unicode equivalence, cross-workspace isolation, conflicting filters, model changes, analysis failures, imported knowledge persistence, definition isolation and idempotent Recalc.
- Benchmark cold and warm runs with representative collections. Batch analysis and avoid repeated model initialization or unchanged note writes.
- Use separate development environments initially; determine supported Python/Anki versions experimentally. Linux is the initial development platform, not an exclusive long-term target.
- Preserve the fork's upstream AGPL-3.0 obligations and attribution. Choose a compatible permissive license for independently authored lang-analyze code if desired, subject to dependency review. Review model, dictionary and corpus licenses separately; do not bundle unlicensed data or proprietary audio.
- Keep operation local-first, with no mandatory LLM or network service. Document model downloads and any optional external data transfers.

## 10. Open decisions and research gates

These are deliberately unresolved until evidence is available:

- Exact upstream database lifecycle, schema and known-morph import behavior.
- Precedence of manual unknown overrides and review-derived known status.
- Best Ancient Greek analyzer/model and normalization conventions on representative texts.
- Direct imports versus persistent isolated analyzer workers; batch protocol.
- Precise workspace storage/configuration format and migration strategy.
- Whether and when to extract the vocabulary layer into an independent package.
- Supported runtime matrix, final note-field mapping and public release packaging.

See `ROADMAP.md` for implementation order and `AGENTS.md` for development rules. Update this document when experiments invalidate assumptions; do not treat illustrative signatures as frozen implementation requirements.
