# Glosset — Roadmap

**Status:** Initial plan; milestones are proposed, not completed unless explicitly checked. Progress is measured by working software and acceptance tests, not calendar deadlines.

## Release strategy

Deliver small usable increments. The first independently useful deliverable is lang-analyze; the first major add-on deliverable is isolated multilingual workspaces. The initial complete Glosset release adds flexible cards and adaptive definitions. The interactive reader follows the stable core, while its vocabulary persistence and token-offset requirements are considered from the beginning.

## M0 — Project foundation

- [x] Choose the name Glosset.
- [x] Create the umbrella and component repositories; retain AnkiMorphs fork history.
- [x] Establish a VSCode workspace and umbrella AGENTS.md.
- [ ] Review and commit ARCHITECTURE.md, ROADMAP.md and README.md.
- [ ] Verify submodule URLs and public, reproducible commit pointers.
- [ ] Check component licenses and establish component-specific development instructions.
- [ ] Document clean development checkout and test environment setup.

**Exit criterion:** A contributor can clone the superproject recursively and understand the project and its first task. Existing uncommitted changes are not lost. The checked items reflect the initial setup reported by the project owner; repository contents and clean-clone behavior still require verification.

## M1 — Upstream investigation and baseline

**Start here for the first Codex coding-session task.** Conduct a read-only investigation of `components/anki-morphs` before implementing features.

- [ ] Trace database initialization, paths, schema, connections, lifetime and migration.
- [ ] Trace the complete Recalc flow and note-filter selection.
- [ ] Identify known lemma/inflection calculation and imported-known-morph persistence.
- [ ] Locate every database consumer, cache and global/singleton assumption.
- [ ] Inspect morphemizer interfaces, batch behavior and spaCy environment isolation.
- [ ] Run upstream tests in a disposable development environment; record versions, failures and limitations.
- [ ] Write `docs/research/ankimorphs-audit.md` with source paths, symbols, call paths and recommended incremental changes.

**Exit criterion:** We can explain where workspace isolation must be introduced, whether external knowledge survives Recalc and which tests establish upstream behavior. Unknowns are recorded explicitly; do not invent solutions before inspecting the code.

## M2 — lang-analyze standalone alpha

- [ ] Experiment with Modern Greek spaCy and Ancient Greek greCy/OdyCy outside Anki.
- [ ] Establish a minimal token API with surface, lemma and optional original-text offsets.
- [ ] Implement a spaCy backend, model configuration and explicit failure behavior.
- [ ] Implement CLI JSON, TSV and lemma outputs.
- [ ] Add Unicode normalization and offset tests (including combining marks and contractions).
- [ ] Build small manually checked Greek fixtures, including authentic Attic prose and simple modern dialogue; measure tokenization and lemma errors.
- [ ] Add package metadata, optional dependencies, installation documentation and CI.

**Exit criterion:** A clean environment can install the package, analyze representative texts in two languages, run fast unit tests without heavyweight models and run separately documented real-model integration tests. Results and known limitations are reproducible. Tag a development alpha if appropriate.

## M3 — Multilingual workspace alpha

- [ ] Make upstream database paths explicit/configurable while preserving single-workspace behavior.
- [ ] Establish stable workspace identity and map note filters to workspaces.
- [ ] Reject conflicting cross-workspace assignments.
- [ ] Adapt Recalc, caches, browser, readability, imports/exports and other database consumers.
- [ ] Preserve manually registered/imported vocabulary across Recalc, using upstream mechanisms where sufficient.
- [ ] Define effective knowledge precedence and expose a small workspace-scoped vocabulary interface.
- [ ] Prototype safe migration and reconstruction without altering Anki card IDs or review history.

**Exit criterion:** Two workspaces in one disposable Anki profile can independently process notes; identical lemma strings do not leak knowledge between them. External known words with no cards survive Recalc. Existing single-workspace behavior passes regression tests. No production collection is needed for testing.

## M4 — Analyzer integration and additional languages

- [ ] Implement a generic lang-analyze morphemizer adapter; preserve existing upstream adapters.
- [ ] Verify batch processing, model reuse and equivalent CLI/add-on results.
- [ ] Test runtime dependency compatibility; implement persistent isolated workers only if needed.
- [ ] Add Stanza for Bulgarian and test it; validate Italian spaCy configuration as needed.
- [ ] Compare Ancient Greek alternatives (Stanza, Dilemma) only when useful to assess real accuracy problems.
- [ ] Test cache invalidation after backend/model/configuration changes.

**Exit criterion:** The integrated add-on works with at least two workspace configurations and more than one linguistic backend, with documented setup and predictable failure behavior. An analyzer failure does not silently mark vocabulary known or corrupt a workspace.

## M5 — Reference flashcard workflow

- [ ] Provide optional note types/templates with one scheduled card per note.
- [ ] Support audio-first, text-first and combined presentation, with workspace defaults and note overrides.
- [ ] Preserve hidden sentence/transcription for analysis; implement missing-audio text fallback.
- [ ] Document lemma-oriented learning and manual exceptions for homonyms and phrases.
- [ ] Investigate duplicate target detection; never automatically delete or merge cards.

**Exit criterion:** A Modern Greek audio-first and an Ancient Greek text-first collection can be reviewed using normal Anki scheduling. Adding audio or changing presentation preserves review history. Existing note types remain usable.

## M6 — Adaptive definitions beta

- [ ] Map bilingual, native and generated definition fields to configured note types.
- [ ] Implement pure definition eligibility logic and integrate it after known-vocabulary calculation in Recalc.
- [ ] Cache analysis with appropriate invalidation; handle missing, empty and failed analyses safely.
- [ ] Exclude native definition vocabulary from known-word calculation and prioritization.
- [ ] Preserve an optional bridge-language hint; document reversible unlocking and opt-out.
- [ ] Verify generated fields sync and render on a supported mobile Anki client without database access.

**Exit criterion:** A card switches to a native definition when all required lemmas become known, including words imported without cards. Unknown definition vocabulary never changes sentence priority or learner knowledge. Repeated Recalc is idempotent with respect to generated fields. Review history remains intact.

## M7 — First stable public release (target v1.0)

- [ ] Establish supported Anki/Python/platform matrix and reproducible packaging.
- [ ] Validate migration, backups, rebuilds and recovery from interrupted processing.
- [ ] Provide workspace vocabulary export/import and document desktop/mobile synchronization limits.
- [ ] Measure representative collection performance and resolve correctness blockers.
- [ ] Complete user, developer, methodology and contribution documentation.
- [ ] Review licensing, model distribution, third-party notices and privacy behavior.
- [ ] Publish versioned component releases and tested superproject revisions; evaluate PyPI and AnkiWeb distribution.

**Exit criterion:** A new user can install the supported configuration, set up multiple languages, review cards and recover their important data using documented procedures. Release requires evidence from tests and real use, not simply completion of feature checkboxes.

## M8 — Interactive reader and vocabulary discovery (post-core)

- [ ] Validate a public vocabulary query/classification interface and safe concurrent access strategy.
- [ ] Prototype plain-text import and token highlighting using original text offsets.
- [ ] Distinguish unclassified, explicitly unknown and known lemmas.
- [ ] Allow classification of occurrences and update related lemma highlighting.
- [ ] Implement explicit reading completion for the confirmed scope: mark remaining unclassified words known, preserve explicit unknowns.
- [ ] Preview bulk changes and provide undo without clobbering later independent edits.
- [ ] Save reading progress, integrate persistent external knowledge and verify Recalc respects it.
- [ ] Collect candidate sentences for later mining; add dictionary lookup only after the basic workflow works.

**Exit criterion:** A learner starting with an empty vocabulary database but existing language knowledge can classify a text, register familiar vocabulary without flashcards and subsequently benefit from sentence prioritization and adaptive definitions. Closing or skipping a text does not mark its vocabulary known. Manual unknowns and reading knowledge survive Recalc.

The reader's framework and repository layout are deferred. A small disposable proof of concept may be useful earlier to validate interfaces; do not start a full reader before the core works.

## M9 and beyond — Independent extensions

Potential projects, not release commitments:

- Corpus coverage and selection of comprehensible input.
- Mining candidate sentences and deduplicating target vocabulary.
- Optional external native-definition generation constrained by known/common vocabulary and intended sense.
- Synchronized audio/transcript reading and listening-based classification.
- Additional analyzer backends for Japanese, Chinese, Coptic, Old English and other languages as needed.
- User corrections, multiword vocabulary items and contextual dictionary lookup.
- Active speaking/writing exercises linked to material encountered during immersion.

Evaluate each extension independently. Do not add a new scheduling engine, mandatory LLM service, grammatical mastery model or general-purpose server merely to prepare for future possibilities.

## Cross-cutting development rules

Keep milestones small enough for review. Each behavioral change should include relevant tests, documented assumptions and a clear completion criterion. Commit component changes before updating superproject pointers. Retain upstream attribution and minimize unrelated refactoring. Record significant decisions in ADRs; revise architecture and roadmap when evidence warrants it.

## Immediate next action

Run the M1 source audit in Codex. Ask for a report, not implementation. Then review its findings, update open architectural decisions and select the smallest testable implementation task. In parallel or afterwards, run standalone Greek analyzer experiments for M2. Avoid scheduling a large refactor until the baseline and data ownership are understood.
