# AnkiMorphs architectural investigation — M1

Audit date: 2026-12-09. Component revision: `4d6759b480657518e92bc85a6a325c4b1b30cf7d` (`archiving repo`, 2026-10-23); declared add-on version: `6.4.0` in [ankimorphs_globals.py][globals].

## Scope and evidence

This report follows [AGENTS.md](../../AGENTS.md), the intended design in [ARCHITECTURE.md](../../ARCHITECTURE.md), and the M1 research requirements in [ROADMAP.md](../../ROADMAP.md). No component-specific `AGENTS.md` or existing umbrella `docs/decisions/` directory was found. Component contribution guidance and developer documentation were inspected. The component README declares upstream archived; this is a finding about the checked-out revision, not an independently verified statement about current hosting.

Evidence labels used below:

- **Source-verified:** traced in the checked-out implementation; does not imply a successful Anki runtime test.
- **Probe-verified:** exercised selected original definitions with standard-library-only scaffolding, without importing the add-on or opening an Anki profile. Reproduction is in the appendix.
- **Runtime-verified:** exercised by the upstream suite in the isolated Linux/Python 3.13 environment documented in section 6; this does not establish packaged Anki or other-platform compatibility.
- **Proposed:** a recommendation for later implementation, not existing behavior.
- **Unresolved:** needs a supported environment, integration experiment, or policy decision.

Only this report was added to the project. Implementation, architecture, roadmap and submodule revisions were not changed. The initial audit installed no dependencies; after the owner authorized installation, a separate Python 3.13 runtime, dependencies and model resources were installed under `/tmp` for the follow-up baseline. No commits, pushes or production collection operations were performed. The pre-existing untracked `AGENTS.md` and `glosset.code-workspace` were left alone.

## Principal findings

1. **Source-verified:** the storage unit is one Anki profile, not a language. `AnkiMorphsDB(db_path=...)` already supports an explicit path, but production construction uses its profile-wide default. Morph identity contains no language, analyzer or workspace.
2. **Source-verified:** Recalc reconstructs `Morphs` on every run, even when extracted card morphs are reused. It aggregates selected cards and optionally rereads CSV knowledge sources. Writing external classifications directly into `Morphs` is not durable.
3. **Source/probe-verified:** CSV imports can establish known vocabulary with no cards, repeatedly, while the files remain enabled and available. However, the existing exporter excludes such vocabulary because it joins through card mappings. This is not a complete authoritative knowledge persistence/export interface.
4. **Source-verified:** batching and model reuse already exist. spaCy uses `nlp.pipe(items, as_tuples=True)` and cached models. Its separate installation environment is imported into Anki's process via `sys.path`, not executed as an isolated analysis worker. CAMeL follows a similar arrangement; MeCab does use a persistent subprocess.
5. **Source/probe-verified:** changing database paths alone cannot isolate workspaces. Filter matching, process-wide caches, names, configuration, review skipping, exports, statistics and maintenance hooks also need explicit scope. A cached `Morpheme` knowledge result can cross between equal objects carrying different intervals.
6. **Runtime-verified baseline:** after an initially blocked attempt, the owner authorized installing dependencies. On Linux/Python 3.13 with the upstream pins, the core selection passed **130 tests** and the full suite passed **202 tests**, with no failures, skips or xfails. Section 6 records models, resources, warnings, seed and the offscreen-display adjustment. This is a fixture-based baseline, not a packaged desktop/mobile support claim.

## 1. Storage, initialization and lifetime

### Paths and configuration

The source path is [ankimorphs_db.py][db], class `AnkiMorphsDB`:

```text
AnkiMorphsDB.__init__(db_path=None)
  -> explicit db_path, otherwise class attribute test_db_path
  -> otherwise Path(mw.pm.profileFolder(), "ankimorphs.db")
  -> sqlite3.connect(db_path)
```

Even explicit-path construction asserts that `mw` and `mw.pm` exist. Thus the current constructor is not an Anki-independent database API. `test_db_path` is a process-wide test seam, not a suitable workspace selector. There is no singleton connection: callers create separate connections to the same implicitly chosen file.

[ankimorphs/__init__.py][entry] calls `main()` on import, registering hooks. On `profile_did_open`, `load_am_profile_configs()` precedes `init_db()` and `create_am_directories_and_files()`. `init_db()` creates missing tables. The directory initializer creates profile-level `names.txt`, `known-morphs/`, and `priority-files/`.

[ankimorphs_config.py][config] documents and implements two configuration locations: Anki's add-on `meta.json` is the active configuration store, shared across profiles; `ankimorphs_profile_settings.json` in each profile is loaded into that active store when the profile opens. `get_config_dict()` reads through `mw.addonManager.getConfig()`. `update_configs()` writes both active config and the profile JSON. A profile with no saved file resets to defaults. `AnkiMorphsExtraSettings` in [extra_settings/ankimorphs_extra_settings.py][extra-settings] stores UI/export preferences and the previous add-on version in profile-level `ankimorphs_extra_settings.ini` using `QSettings`.

### Actual schema

`AnkiMorphsDB.create_all_tables()` creates five tables:

| Table | Columns and identity | Role |
| --- | --- | --- |
| `Cards` | `card_id` primary key; `note_id`, `note_type_id`, `card_type`, `tags`, `expression_hash`, `memory_strength` | Selected collection-card snapshot and extraction hash |
| `Card_Morph_Map` | Composite primary key `(card_id, morph_lemma, morph_inflection)` | Unique morph presence on each card; no token order or occurrence count |
| `Morphs` | Composite primary key `(lemma, inflection)`; `highest_lemma_learning_interval`, `highest_inflection_learning_interval` | Rebuilt effective knowledge index |
| `Seen_Morphs` | Composite primary key `(lemma, inflection)` | Transient review-session/day data for skipping |
| `Extraction_Signature` | `signature TEXT`, no declared key | Application-managed single signature for the whole database |

There is no language, workspace, backend identity, provenance, explicit unknown classification or original-text span in these tables. Part-of-speech metadata is not persisted. [Developer database documentation][db-docs] is stale: it describes three tables and older column layouts. Source is the authority for this audit.

`Card_Morph_Map` declares foreign keys referring to `card(id)` and `morph(lemma, inflection)`, which do not match the actual `Cards` and `Morphs` table names/columns. No foreign-key enabling pragma was found; the probe reports `PRAGMA foreign_keys = 0`. Cleanup is application-driven. **Proposed:** do not enable enforcement incidentally during workspace work; first correct and test the schema separately if needed.

### Transactions, cleanup and migration

`AnkiMorphsDB.__exit__()` commits on success, rolls back on exception, then closes. Most mutators also use `with self.con:`, so they commit individual operations internally. An outer `with AnkiMorphsDB()` is **not** a transaction covering all nested method calls. Some consumers close manually; browser and exporter paths, `drop_seen_morphs_table()`, and exception paths do not consistently close explicitly. Connection cleanup is not uniformly guaranteed by `finally` blocks.

No numbered schema migration framework or schema-version pragma was found. `has_current_cards_schema()` compares the complete `Cards` column-name list. `caching._cached_morphs_are_reusable()` also checks the extraction signature. A mismatch causes `drop_all_tables()` followed by recreation. This is cache reconstruction, not migration of authoritative knowledge. At profile initialization, `CREATE TABLE IF NOT EXISTS` alone does not upgrade existing tables.

Other destructive paths are `__init__._reset_database_background()` (explicit user reset: drop/recreate all five tables), and `ankimorphs_db._on_failure()` (any `sqlite3.OperationalError` in the seen-morph rebuild failure callback drops all tables). `cleanup_profile_session()` drops `Seen_Morphs` on profile close.

`replace_morph_table()` deliberately keeps its delete and insertion in one transaction. Recalc clears the extraction signature before updating the cache and restores it after successful cache population. Interrupted cache writes should force a full rebuild on the next Recalc; existing interruption tests exercise this intended recovery. Nevertheless, Recalc has multiple committed phases, and there is no transaction spanning the add-on database, Anki collection updates, and every workspace. A valid extraction signature certifies the extraction cache, not successful completion of later card/note updates. **Unresolved:** runtime locking, cancellation and crash recovery across those boundaries.

## 2. Recalc and filter execution paths

### Entry and selection

[ankimorphs/__init__.py][entry] wires the Tools action and toolbar to [recalc_main.recalc()][recalc]; `recalc_on_sync()` can also trigger it, with a startup-sync guard.

```text
recalc()
  -> get_read_enabled_filters(), get_modify_enabled_filters()
  -> _check_selected_settings_for_errors()
  -> optional extra-field confirmation
  -> QueryOp background: _recalc_background_op(read_filters, modify_filters)
       -> caching.cache_anki_data(config, read_filters)
       -> _update_cards_and_notes(config, modify_filters)
  -> success: redraw toolbar, finish progress, show completion
```

The settings preflight validates configured note type, field, morphemizer and priority-file existence. It does not resolve workspace assignments or reject overlapping filters. Read and modify flags are independent.

[anki_data_utils.create_card_data_dict()][anki-data] resolves the selected field index, then `_get_anki_data()` joins Anki `cards` with `notes`. Selection uses note type and all included/excluded tags, not deck or language. Every included tag is required and every excluded tag must be absent. Although some annotations call these strings, `config.json` stores include/exclude tags as lists and queries iterate them. With `preprocess_ignore_suspended_cards_content`, suspended cards are excluded except those bearing the manual-known tag.

`AnkiCardData` strips HTML from the selected field and replaces literal `<br>` with newlines first. Recalc lowercases that expression and applies configurable bracket/number/custom-character removal before analysis. All matching card templates are considered; analysis is keyed by card ID, so sibling cards can duplicate analysis and collection-frequency contributions.

### Cache refresh

[recalc/caching.py][caching], `cache_anki_data()`:

1. Calculate/check the database-wide signature and `Cards` schema; drop/recreate tables if not reusable.
2. Clear the signature, load previous card-expression hashes and track orphaned card IDs.
3. For each read filter, fetch current cards, batch only changed/new expressions through `_extract_and_assign_morphs()`, and append snapshot/mapping rows. Morphs on each extracted card become a set.
4. Replace all `Cards` rows. If reusing the cache, remove mappings for orphaned/re-extracted cards; insert current extracted mappings.
5. Rebuild morph evidence from `MAX(Cards.memory_strength)` grouped by lemma/inflection. Optionally append CSV evidence, deduplicate by greatest strength, propagate lemma maxima, and replace `Morphs`.
6. Store the signature, close, and rebuild today's seen morphs from the updated mappings.

The signature covers add-on version, extraction preprocessing flags, configured custom characters, cached names-file contents, and sorted `(note_type, field, morphemizer_description)` read-filter tuples. Per-card BLAKE2 hashes cover the field, morphemizer description and stripped expression. Tags and suspended-card selection are deliberately dealt with through current membership/orphan processing, rather than signature invalidation.

**Gap:** neither cache identity nor `spacy_wrapper.get_nlp()` includes the installed backend/model version, model contents, normalization version or arbitrary analyzer configuration. Replacing a model under the same name can reuse stale analyses and a stale loaded model. No NFC normalization step was found in the extraction/import path.

### Overlap semantics and modification

Several read filters can contribute mappings for one card; the effective mappings are their union. `INSERT OR IGNORE` keeps the first `Cards` row for a duplicate card ID. `_every_card_has_one_source_of_morphs()` conservatively disables reuse whenever any note type has different `(field, morphemizer)` sources, even if tag filters would make their card sets disjoint. It does not reject the filters.

`_update_cards_and_notes()` opens the same default database and loads `get_card_morph_map_cache()`. It selects each modify filter's cards from cached `Cards`, again by note type and tags. A card absent from all read filters is absent from this update stage, even if a modify filter matches it. `handled_cards` makes the first matching modify filter win. This is per **card**, not per note; sibling-card note writes deserve dedicated testing.

[CardMorphsMetrics][metrics] computes unknowns, learning counts and priorities from the cached intervals. Zero means unknown; positive but below threshold means learning/fresh; threshold or greater means known. Learning morphs therefore are not in its `unknown_morphs` list. Collection priorities count mapping rows, not token occurrences, with alphabetical tie-breaking.

[CardScore][score] combines a one-million penalty per unknown morph with weighted frequency/length/learning terms, caps the integer score, and assigns it to new-card `due`. Settings can move cards to the end or suspend them through [tags_and_queue_utils][tags]. [extra_field_utils][extra-fields] can add fields to note types and update generated morph/count/score/highlight fields. Review cards follow a separate tag-update branch. Only changed cards/notes are collected for `mw.col.update_cards()` and `mw.col.update_notes()`.

Optional `_add_offsets_to_new_cards()` / `_apply_offsets()` delays additional cards having the same single unknown item. It does not delete or merge duplicates and does not guarantee one scheduled card per lemma. These grouping dictionaries must remain within workspace scope. The helper iterates handled cards and has no explicit new-card-type guard inside it; confirm edge cases before promising that offset behavior cannot affect review cards.

Source inspection found no card recreation or review-log rewrite in the main Recalc path. It intentionally changes new-card positions, optionally queues, note tags and fields; this is not a no-op on collection scheduling data. Existing tests are not a complete guarantee that all card IDs, review logs and scheduling properties remain unchanged during future migrations.

### Filter mismatch outside Recalc

`ankimorphs_config.get_matching_filter()`, `get_matching_read_filter()` and `get_matching_modify_filter()` return the first matching **note type**; they do not inspect tag include/exclude conditions. Reviewer skipping, browser actions and just-in-time highlighting use these helpers. This contradicts comments suggesting a complete note-type-and-tags match. **Proposed:** introduce one tested assignment resolver for workspace routing; retain existing single-workspace overlap behavior unless a separate behavior change is approved. A note must not silently route to different workspaces across these entry points.

## 3. Vocabulary knowledge and external persistence

### Review-derived and tagged knowledge

`caching._get_card_memory_strength()` uses this precedence:

| Evidence | Strength |
| --- | --- |
| Automatic-known or manual-known note tag | Configured known threshold, even if card is new |
| New card without those tags | `0` |
| Learning card | `1` |
| Other card, stability option enabled | `max(1, floor(stability))` |
| Other card, stability option disabled | Card interval |

`anki_data_utils._get_anki_data()` reads FSRS stability from `cards.data` JSON with guards for empty/invalid data. Recalc does not independently replay review history. `get_morphs_with_highest_intervals()` takes the greatest strength of all selected cards bearing each pair. `_update_learning_intervals()` computes the maximum across a lemma's inflections. In lemma evaluation mode it writes that maximum into **both** interval columns for every inflection; in inflection mode it preserves each inflection's strength and updates only the lemma column. Knowledge can fall after forgetting/removing cards, subject to remaining tags/import evidence.

Known tags are note-level. [reviewing_utils._set_card_as_known_and_skip() / reviewer shortcuts][review] persist the manual tag through Anki, bury the new card and update today's seen data; Recalc subsequently treats every extracted morph on that note's selected field as known. This is sentence/card classification, not a standalone lemma correction API. The browser's `run_already_known_tagger()` also adds the manual-known tag.

Automatic-known tags are both generated output and input evidence on the next run. Thus a derived known tag can sustain known status, including after source knowledge is removed or sentence text changes. **Proposed:** migration must audit this feedback; reconstructing a workspace from existing tagged notes is not necessarily an independent reconstruction of original review evidence. Do not silently erase user tags to solve it. Explicit-unknown precedence will also need to account for this feedback.

### Imported known words

`caching._get_known_morphs_files()` recursively reads all `*.csv` under the profile's `known-morphs/` when `read_known_morphs_folder` is enabled (default is false). Headers are case-insensitive for backward compatibility:

- `Morph-Lemma` alone produces `(lemma, lemma)`.
- `Morph-Lemma` plus `Morph-Inflection` produces the supplied pair.
- Each imported row gets the current known threshold in both interval fields; duplicate evidence is merged by maximum strength.

Values are not lowercased, NFC-normalized or analyzed during import. Blank/short rows do not receive comprehensive validation; missing headers raise the custom malformed-file exception, but row indexing can raise ordinary errors. Files have no language or workspace declaration. A minimum-format row establishes lemma knowledge, but in inflection mode it does not automatically make every different surface form known.

| Action | Result from source tracing |
| --- | --- |
| Keep files enabled and present; repeat incremental or full Recalc | Rows are reimported, including words with no card mappings |
| Reset the cache, then Recalc with files enabled | Files reconstruct the imported knowledge |
| Remove a file, delete a row, or disable folder import | External-only evidence disappears on next rebuild; cards/tags may independently sustain overlapping vocabulary |
| Insert a manual/external row directly into `Morphs` | Next rebuild replaces it unless cards/files independently reproduce it |
| Delete the only card supporting a manually tagged sentence | Its vocabulary evidence is lost unless another source remains |
| Mark a lemma explicitly unknown | No upstream standalone operation/state exists |

This answers the architecture's persistence gate: upstream CSV files are durable **source documents**, while their imported database rows are derived. They suffice for additive known-word lists kept on disk. They do not implement editable, provenance-aware known/unknown classifications or reversible reading sessions.

### Export is incomplete for card-free vocabulary

[KnownMorphsExporterDialog][exporter] calls `AnkiMorphsDB.get_known_lemmas_with_count()` or `get_known_lemmas_and_inflections_with_count()`. Both start with `Card_Morph_Map` and join `Morphs`. Words present only in `Morphs` have no export row. Readability and status APIs that read `Morphs` directly can recognize them, and toolbar counts can include them, so these consumers disagree about vocabulary scope. **Probe-verified:** an imported `external-only` lemma survived two card-free rebuilds but the lemma-export query returned `[]`.

**Proposed:** preserve source CSVs in backups and migration inventories. Do not present upstream export as a complete backup of external knowledge. Before allowing external writes, retain classifications in an authoritative store outside the tables that `drop_all_tables()` deletes, or explicitly preserve that authoritative table in every rebuild/reset/error path. Whether that store is a table in each workspace DB or a separate source file needs a reviewed decision. A separate service/library is not required now.

## 4. Database consumers and process-wide state

The following inventory comes from searching all production Python sources for `AnkiMorphsDB`, the database filename, SQLite access, caches and mutable globals. Helpers accepting a database are included because they may still read profile-wide configuration.

| Consumer | Actual symbols/path | Isolation work required |
| --- | --- | --- |
| Profile setup and maintenance | [entry module][entry]: `init_db`, `_reset_database_background`, `cleanup_profile_session`, review-answer/undo hooks | Resolve/capture workspace for initialization, reset and seen updates; preserve authoritative state |
| Extraction/knowledge cache | [caching][caching]: `cache_anki_data` | Scope filter lists, source paths, DB, signature and effective knowledge to one workspace |
| Note/card recalculation | [recalc_main][recalc]: `_update_cards_and_notes`, offset helpers | Bind DB/config/caches; validate ownership before writing collection notes |
| Reviewer skipping/manual known | [reviewing_utils][review]: `_get_next_card_background`, `SkippedCards`, manual-known action | Route each scheduled card to its workspace; scope seen/unknown sets and manual classification |
| Browser | [browser_utils.py][browser]: `browse_same_morphs`, `run_view_morphs`; `run_already_known_tagger`, `browse_study_morphs_for_highlighted_morph` also operate through collection tags/searches | Scope mixed selections, matching and text searches; the latter paths do not query the add-on DB |
| Template highlighting | [highlight_just_in_time.py][jit]: `highlight_morphs_jit`, `_get_morph_meta_for_text` | Resolve from note, query that workspace, prevent cached-status leakage |
| Toolbar | [toolbar_stats.py][toolbar]: `MorphToolbarStats.update_stats` | Choose explicit per-workspace display or intentional labelled aggregation; raw SQL currently counts all `Morphs` |
| Known export | [known_morphs_exporter.py][exporter]: `_export_lemmas`, `_export_inflections` | Explicit workspace and complete authoritative-data coverage |
| Readability | [readability_report_generator.py][readability]: `_populate_tables_with_report`; [generators_utils.py][generators]: `get_highest_learning_intervals` | Bind selected analyzer and vocabulary DB to the same workspace |
| Study plans | [study_plan_generator.py][study-plan]: `write_out_study_plan` | Scope status lookup and output paths; does not write simulated study knowledge back to `Morphs` |
| Progression | [progression_window.py][progress-window]: `_background_process_and_populate_tables`; [progression_utils.py][progress-utils]: `get_progress_reports`, `get_priority_ordered_morph_statuses` | Bind DB, priority selection and threshold; helpers currently fetch global config |
| Priority selection | [morph_priority_utils.py][priority]: `get_morph_priority`, `get_priority_files`, file loaders; [priority_file_generator.py][priority-generator] uses shared generator analysis | Scope collection frequency/file lookup and selected analysis settings; pure priority generation does not itself consume vocabulary DB |
| Names and preprocessing | [name_file_utils.py][names], [text_preprocessing.py][preprocessing] | Scope file paths, cached names and character translation settings |

No second production SQLite connection factory was found outside `ankimorphs_db.py`; `toolbar_stats.py` does issue SQL directly through its connection. Anki collection DB queries are separate and do not become workspace-aware just by changing the add-on path.

Caches and other state requiring a deliberate policy:

- [Morpheme.get_learning_status][morpheme] is an LRU method cache. `Morpheme.__eq__` and `__hash__` use only `(lemma, inflection)`, not intervals or workspace. **Probe-verified:** a known object and an equal unknown object both returned `known` until `cache_clear()`. `_update_cards_and_notes()` clears this cache between recalcs, but there is no general workspace-aware identity. Smallest candidate fix is to remove this cheap status calculation's cache or cache immutable interval inputs; settle with regression tests.
- `AnkiMorphsDB.get_morph_priorities_from_collection` is an LRU cache keyed by DB instance and evaluation mode, cleared in Recalc. It is not keyed only by lemma, but can retain stale results/instances outside that lifecycle. `get_card_morph_map_cache()` itself creates a local snapshot with one shared `Morpheme` object per pair; do not share that knowledge-bearing snapshot across workspace runs.
- `name_file_utils.get_names_from_file()` is a zero-argument process-wide cache; only the add-name action clears it in production. Profile close/open does not clear it. Its cached contents also feed the extraction signature. An on-disk edit or profile switch can therefore retain old names until another invalidation/restart.
- `text_preprocessing.global_translation_table` is process-wide; updated on profile open and settings save. Workspace-specific character rules cannot rely on a single mutable table. The generator path already demonstrates passing an explicit translation table.
- `morphemizer_utils.available_morphemizers` and `morphemizers_by_description` are initialized once. spaCy/CAMeL module flags and models/analyzers are global. `spacy_wrapper.get_nlp(model_name)` caches by model name; `camel_wrapper.get_analyzer(db_name)` caches eight analyzers. Sharing immutable analysis resources can be safe when the full analysis configuration matches, but must never share learner state.
- `mecab_wrapper` caches a single subprocess and expression analyses; `jieba_wrapper` caches expression analyses. Returned `Morpheme` objects are mutable, and just-in-time highlighting assigns knowledge intervals to analyzer-produced objects. Keep knowledge enrichment outside reusable analysis objects or copy before mutation; test before enabling concurrent/multi-workspace analysis.
- Entry-module `_startup_sync`, `_updated_seen_morphs_for_profile`, `_showed_update_warning`; reviewer undo state; browser reference; registered dialog names and QSettings are profile/process scoped. They are not all vocabulary caches, but one selected-workspace global cannot safely replace per-operation routing. Tag-selector UI globals similarly are UI state, not independent knowledge stores.
- String-concatenated `lemma + inflection` keys occur in seen/status/review/generator helpers. Pairs such as `('ab', 'c')` and `('a', 'bc')` collide even within one workspace. This is a separate correctness issue; prefer tuple keys when these paths are changed. Do not confuse it with the stronger database composite primary key.

`AnkiMorphsDB.get_new_cards_seen_today()` searches collection-wide introduced cards for read-enabled note types plus manually-known buried cards; its search does not mirror tag filters. Mapping through a workspace's own `Card_Morph_Map` can constrain results, but the static rebuild/drop/insert-names methods currently reopen the default DB. Pass captured workspace context into every background operation, creating connections in the thread that uses them. Do not switch a global path while a `QueryOp` is pending.

## 5. Morphemizers and dependency isolation

[Morphemizer][morphemizer] is an ABC with `init_successful()`, `get_description()`, and:

```text
get_morphemes(items: list[tuple[str, int]]) -> Iterator[tuple[list[Morpheme], int]]
get_processed_morphs(config, items) -> Iterator[tuple[list[Morpheme], int]]
```

The base processed method removes configured names after raw extraction. spaCy and CAMeL override that processed method; their `get_morphemes()` implementations yield a dummy empty result and direct callers there would get incorrect output. The practical adapter entry point is `get_processed_morphs()`. Integer keys preserve association with input cards; generators use dummy keys where identity is unneeded. Recalc does not validate that every key appears exactly once, so a future adapter must reject missing/duplicate/unexpected results rather than silently accepting incomplete output.

[morphemizer_utils][registry] lazily discovers a space splitter, companion MeCab/Jieba add-ons, installed spaCy models and available CAMeL databases. Selection is by description string, not a stable backend/config object.

| Backend | Implementation and batching | Isolation actually implemented |
| --- | --- | --- |
| Simple splitter | `SimpleSpaceMorphemizer.get_morphemes()` loops sentences, splits whitespace, lowercases, uses word as lemma and inflection | Pure Python; no linguistic lemmatization |
| spaCy | [SpacyMorphemizer.get_processed_morphs()][spacy-morph] calls cached `get_nlp()`, then `nlp.pipe(..., as_tuples=True)`; uses `lemma_` and surface `text`; filters POS, punctuation, names/numbers | [spacy_wrapper][spacy]: packages installed in `addons21/spacy-venv-python-MAJOR_MINOR`, site-packages appended to Anki `sys.path`; analysis runs in-process |
| MeCab | [mecab_morphemizer.py][mecab-morph] loops keyed sentences; [mecab_wrapper.py][mecab] uses cached expression results and cached `_spawn_mecab()`; lock serializes stdin/stdout exchanges | Persistent native subprocess from companion add-on `1974309724` or development package; not a new process per sentence |
| Jieba | [jieba_morphemizer.py][jieba-morph] loops keyed sentences; [jieba_wrapper.py][jieba] imports companion module and caches expression results; retains CJK strings | In-process companion add-on `1857311956` or development package |
| CAMeL | [CamelMorphemizer][camel-morph] loops sentences/whitespace words, selects highest `pos_lex_logprob` analysis; cached analyzer with internal word cache | [camel_wrapper][camel]: separate installation venv but same-process imports; configures process environment including `CAMELTOOLS_DATA` |

`spacy_wrapper.get_nlp()` loads the named model once, disables pipes outside `LANGUAGE_PIPE_CONFIGS`, and adds Chinese/Korean lemma adaptations. Modern Greek `el` is configured. Ancient Greek `grc` is absent: an unrecognized language defaults to no enabled pipes, so simply pointing the wrapper at a new Ancient Greek model is not validated integration. Its public model-manager language menu is also hardcoded. Third-party model compatibility remains an experiment, not a verified capability.

`create_spacy_venv()` / `create_camel_venv()` use subprocesses for **installation**, and managers ask for an Anki restart after changes. `get_python_binary()` prefers `aqt.package.venv_binary('python')`, otherwise accepts a Python-named `sys.executable`, otherwise returns `None`. Source explicitly handles self-contained Anki builds lacking a bootstrap interpreter; `python_binary_test.py` tests the branches. This does not establish a supported distribution/runtime matrix. The runtime spaCy installer upgrades unpinned spaCy/six, whereas development requirements pin versions, another reproducibility difference.

Only `ModuleNotFoundError` is caught during optional Python-backend imports. ABI/import conflicts and model-load failures can propagate. CAMeL specifically skips no-analysis words and `re.error` failures; no structured per-item failure reaches consumers. `CardMorphsMetrics` treats a missing card mapping as an empty result, and tag logic can classify a zero-unknown/zero-learning note as automatically known even though `CardScore` sends morphless cards to the end. **Proposed:** the lang-analyze boundary must distinguish a legitimate empty analysis from failure and must not silently convert either missing results or unsupported models into known vocabulary.

**Follow-up dependency finding:** installed CAMeL Tools `data/catalogue.py` unconditionally creates `Path.home() / '.camel_tools'` before applying `CAMELTOOLS_DATA`. Its CLI also requires the overridden data directory to exist. Resource setup initially failed until the `/tmp` directory was created. Even with an explicit data location, a fresh restricted runtime therefore needs permission to create the default directory or must already have it. The otherwise empty home directory created by this dependency was removed after testing. No add-on change was made to hide this behavior.

**Feasibility:** a thin keyed batch adapter is compatible with upstream's current call pattern. Keep `lang-analyze.Token` independent of `Morpheme`, map lemma/surface only at the add-on boundary, and keep original-text offsets in the standalone library. Existing lowercasing and character deletion mean upstream processed strings cannot directly supply original-text offsets. Investigate a persistent worker only after measuring actual runtime incompatibility; the current spaCy venv is not evidence that dependency isolation is solved.

## 6. Tests, tooling and baseline

### Existing test evidence (inspected and subsequently executed)

Tests live in [test/tests/](../../components/anki-morphs/test/tests/), with SQLite/Anki fixtures in `test/data/`. [fake_environment_module.py][fake-env] copies collection and add-on DB fixtures into pytest `tmp_path`, patches module-local `mw` references, sets `AnkiMorphsDB.test_db_path`, and points companion discovery at shipped fixtures. Tests use real Anki `Collection` APIs under a mocked main window. The fixture toggles spaCy/CAMeL `testing_environment`, bypassing production venv-path loading. It does not test actual packaged Anki isolation. Many modules import this fixture, so even nominally pure tests require the Anki/Qt environment during collection.

| Area | Useful existing evidence |
| --- | --- |
| Recalc behavior | `recalc_test.py::test_recalc`: expected due values, tags and generated fields across lemma/inflection, imported knowledge, stability and card-handling cases; `test_recalc_with_default_settings`, `test_recalc_with_invalid_known_morphs_file` |
| Incremental/full equivalence | [incremental_caching_test.py][incremental-tests]: mutation matrix compares cached and full rebuild results; text changes, note/card membership, filter/analyzer changes, names, threshold/preprocess changes |
| Knowledge rebuilding | `test_highest_learning_intervals_go_down_when_a_card_is_forgotten`, `test_removing_a_note_leaves_no_morphs_behind`, `test_a_card_leaving_its_note_filter_leaves_no_morphs_behind` |
| Imported knowledge | `test_known_morphs_files_are_reimported_on_every_recalc` clears `Morphs` and checks reconstruction; it is not a complete test of card-free export, file removal or explicit unknown overrides |
| Overlap/cache invalidation | `test_overlapping_filters_on_one_note_type_disable_the_cache`, `test_two_filters_reading_different_fields_keep_the_morphs_of_both`, addon-version/old-schema/names/field/morphemizer invalidation tests |
| Recovery/seen state | Two interrupted-Recalc tests verify signature invalidation/re-extraction; `test_recalc_rebuilds_morphs_seen_today_from_the_updated_card_morph_map` |
| Reset safety | `database_reset_test.py::test_reset_database_clears_cache_without_changing_collection`, `test_declining_reset_preserves_database` |
| Other consumers | `review_test.py`, `known_morphs_exporter_test.py`, `morph_priority_test.py`, `progression_test.py`, `generators_test.py`, `text_highlighting_test.py`, `text_preprocessing_test.py`, `space_morphemizer_test.py`, `algorithm_test.py`, `config_test.py` |
| Real engines/bootstrap | `spacy_test.py` (including Modern Greek), `mecab_and_jieba_test.py`, `camel_test.py`, `python_binary_test.py`; engine tests require corresponding models/resources |

`test/recalc_helpers.py::dump_collection()` records card ID, due, queue, type, fields and tags. It does not compare `revlog` or every scheduler property. Some tests turn collection-open errors into `xfail`; none occurred in the fixed-seed baseline below. No existing workspace, explicit unknown, model-version invalidation or definition-isolation test was found.

### Declared environment and commands

[requirements.txt][requirements] pins Anki/AQT `26.8.1`, pytest `9.1.1`, spaCy `3.8.16`, PyQt6/Qt6 `6.6.1` and WebEngine `6.6.0`, among other tools. [build.yml][ci] targets Python `3.13` on Linux/macOS/Windows, runs pre-commit and the full suite (excluding CAMeL on Windows). This is declared CI intent, not evidence that this revision's matrix currently passes.

[setup-spacy-models.sh][setup-spacy] downloads 24 model packages through spaCy without fixed model artifact hashes. [setup-camel-packages.sh][setup-camel] installs CAMeL Tools `1.6.0` and three morphology resources. Real-model setup is substantial and network-dependent; keep future unit-test requirements separate.

[pyproject.toml][pyproject] discovers `test/tests/*_test.py`, requires seven plugins, sets Qt offscreen through pytest-env, registers backend markers, enforces strict markers and strict xfails, and allows randomized order. The core command in [.pre-commit-config.yaml][precommit] is:

```sh
pytest -m "not (mecab or jieba or camel or spacy)"
```

Marker deselection still imports test modules and does not remove shared Anki/Qt/plugin dependencies. Pre-commit also includes formatters (Black/isort), mypy, pylint, Vulture, spelling, file/config checks and workflow checks; several hooks automatically modify files or fetch hook environments. It was not run during this read-only audit. Developer docs describe Python 3.13, venv setup and Xvfb; no component dependency lock or independently verified clean environment was found.

`bundle_addon.sh` assembles an `.ankiaddon` from `ankimorphs/`; it deletes bytecode and local `meta.json`, and can edit `DEV_MODE`. It was inspected, not executed. Docs are built with mdBook through `.github/workflows/deploy.yml`. [LICENSE][license] contains AGPL-3.0 and [LICENSE-3RD-PARTY.txt][third-party] lists dependency notices. This inspection does not establish complete licensing clearance for companion dictionaries, downloaded models or corpora. Preserve attribution and review those artifacts before distribution.

### Initial blocked baseline attempt

A source/fixture snapshot was copied to `/tmp/glosset-m1-audit-westidrq/anki-morphs`, excluding Git metadata, bytecode, pytest caches and venv directories. A disposable venv was created with `/usr/bin/python -m venv --without-pip --system-site-packages /tmp/glosset-m1-audit-westidrq/venv`. It reused installed system packages; it was **not** a clean pinned environment. No project symlink was installed into Anki.

| Observed environment | Value |
| --- | --- |
| Platform | Linux x86_64, kernel `7.2.15-artix1-1`, glibc `2.44` |
| Python | `3.14.10` |
| SQLite | `3.54.1` |
| Anki / AQT | `26.09.5` / `26.09.5` |
| pytest / PyQt6 | `9.2.0` / `6.12.1` |
| Missing | All seven required pytest plugins, spaCy, CAMeL Tools, `csv-diff` |

Executed from the disposable snapshot:

```sh
PYTHONDONTWRITEBYTECODE=1 /tmp/glosset-m1-audit-westidrq/venv/bin/python -m pytest
```

Result: **exit 4, before test collection**:

```text
ERROR: Missing required plugins: pytest-cov, pytest-env, pytest-expect,
pytest-qt, pytest-randomly, pytest-sugar, pytest-xvfb
```

No required-plugin checks were bypassed. Dependencies were excluded from the initial task, so that attempt stopped here. The subsequent authorization and successful runs below supersede this dependency blocker; the initial failed startup remains recorded for completeness. Standard-library probes are separate evidence from the upstream suite.

### Authorized follow-up: isolated Linux baseline

The owner subsequently authorized installing missing dependencies. `uv 0.13.12` downloaded CPython `3.13.18` (standalone build `20261201`) under `/tmp/glosset-m1-audit-westidrq/python/` and created `/tmp/glosset-m1-audit-westidrq/baseline-venv/` with **system site packages disabled**. The original component checkout was not used as pytest's working directory; the same disposable source/fixture snapshot was used throughout. A temporary user-bin shortcut created by uv and an empty default CAMeL directory created during resource setup were removed; runtime, environment, downloads and test artifacts remain under `/tmp`.

All exact pins in `requirements.txt` were installed without editing the file. The core suite ran **before** downloading any spaCy model or installing CAMeL. For the full suite, the 24 models listed by `setup-spacy-models.sh` were installed as exact **3.8.0** wheels from the `explosion/spacy-models` GitHub releases. The spaCy compatibility manifest selected these versions. CAMeL Tools `1.6.0` and its three setup-script resources were then installed. CPU-only PyTorch avoided unnecessary GPU dependencies. `uv pip check` reported all **174** installed packages compatible; the complete resolved package list is preserved in Appendix B.

| Runtime/resource | Observed version |
| --- | --- |
| Python / SQLite | `3.13.18` / `3.54.1` |
| Anki / AQT | `26.8.1` / `26.8.1` |
| pytest / PyQt6 / Qt runtime | `9.1.1` / `6.6.1` / `6.6.1` |
| spaCy / Thinc / NumPy | `3.8.16` / `8.3.14` / `2.5.5` |
| spaCy models | All 24 setup-script models at `3.8.0`, including `el_core_news_sm`, `en_core_web_sm`, `ja_core_news_sm`, and `de_core_news_md` |
| Japanese tokenizer/dictionary | SudachiPy `0.7.0`, SudachiDict-core `20261015` |
| Other model dependencies | spaCy-pkuseg `1.0.2`, pymorphy3 `2.0.6`, Russian dictionary `2.4.417150.4580142`, Ukrainian dictionary `2.4.1.1.1663094765` |
| CAMeL / PyTorch | `1.6.0` / `2.15.0+cpu` |
| CAMeL data catalogue | `1.6.0`; resources listed below |

The data location was explicitly set with `CAMELTOOLS_DATA=/tmp/glosset-m1-audit-westidrq/camel-data`. The three installed `morphology.db` files matched the catalogue's SHA-256 values:

| Resource | Version | Database SHA-256 |
| --- | --- | --- |
| `calima-msa-r13` | `0.4.0` | `195bc25a333237a2126470da888d7936b59ed3729f9210e0a4194ba43497dd70` |
| `calima-egy-r13` | `0.2.0` | `9b4efa76bc81e2ae1ce84518d381903f4fd15cf4afd892cd3654bc06d26e2181` |
| `calima-glf-01` | `0.1.0` | `0b88b55d09eda8edc2f0009cb3f46d4b2ad8176cf5dc7a17a7b65439f7aaae7d` |

The downloaded catalogue labels MSA/Egyptian resources GPL v2 and the Gulf resource CC BY 4.0. Those resource declarations are distinct from CAMeL Tools' MIT software license and do not constitute a distribution-license review.

**Display adjustment:** the default pytest invocation stalled inside `pytest_xvfb.py::pytest_configure` while `pyvirtualdisplay` waited for Xvfb's display pipe. A 30-second faulthandler dump identified the wait; both stalled startup attempts were interrupted before collection. Successful runs used the plugin's documented `--no-xvfb` option with `QT_QPA_PLATFORM=offscreen`. All required plugins, including pytest-xvfb and pytest-qt, remained installed and loaded; no required-plugin list or test markers were overridden. This establishes offscreen Qt execution, not working Xvfb startup inside this sandbox.

With `baseline-venv/bin/python`, these commands ran from the disposable `anki-morphs/` snapshot:

```sh
QT_QPA_PLATFORM=offscreen PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
XDG_CACHE_HOME=/tmp/glosset-m1-audit-westidrq/cache \
/tmp/glosset-m1-audit-westidrq/baseline-venv/bin/python -m pytest \
  --no-xvfb -m 'not (mecab or jieba or camel or spacy)' \
  --randomly-seed=0 --junitxml=/tmp/glosset-m1-audit-westidrq/core.xml

QT_QPA_PLATFORM=offscreen PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 \
XDG_CACHE_HOME=/tmp/glosset-m1-audit-westidrq/cache \
CAMELTOOLS_DATA=/tmp/glosset-m1-audit-westidrq/camel-data \
/tmp/glosset-m1-audit-westidrq/baseline-venv/bin/python -m pytest \
  --no-xvfb --randomly-seed=0 \
  --junitxml=/tmp/glosset-m1-audit-westidrq/full.xml
```

| Run | Result | Duration | Exit |
| --- | --- | --- | --- |
| Core, before model/CAMeL provisioning | **130 passed, 72 deselected, 7 warnings** | `16.27s` | `0` |
| Full, including real backends | **202 passed, 9 warnings** | `124.79s` | `0` |

Both JUnit reports show zero errors, failures and skipped tests; pytest reported no xfails/xpasses. Full-suite module counts include 25 spaCy cases, 12 CAMeL cases, 2 MeCab/Jieba cases, 31 incremental-cache cases, 23 Recalc cases, 16 generator cases, 8 review cases, 2 exporter cases and 2 database-reset cases. The core selection excludes backend-marked cases, including all review/export/generator cases in this revision; those consumer paths were verified by the **full** run. The seven core warnings are invalid Python escape sequences in the bundled Jieba fixtures; the full run adds two Japanese `Dictionary.create()` deprecation warnings. No implementation changes or fixture expectation updates were made to obtain these results.

Logs and manifests remain in the disposable audit directory: `core.log`, `core.xml`, `full.log`, `full.xml`, `core-diagnostic.log`, `requirements-resolved-initial.txt`, `requirements-resolved-final.txt`, `model-requirements.txt`, and the downloaded CAMeL catalogue/version files. `/tmp` artifacts are temporary; the report preserves the outcome, commands, package versions and resource checksums independently.

**Limits:** one Linux runtime and random seed were exercised. Tests use copied fixtures and a mocked Anki main window, not a packaged Anki profile session. No Windows/macOS/mobile execution, Ancient Greek model, new workspace behavior, migration, representative collection benchmark or model-accuracy corpus evaluation was tested. Formatter/linter/package build hooks were not run because they can modify source or exceed this research task. Successful upstream tests do not cover the additional isolation/persistence risks identified elsewhere in this report.

## 7. Feasibility and smallest safe subsequent steps

Independent per-language workspaces are feasible without replacing upstream schemas or scheduling logic: explicit DB paths, local Recalc snapshots, keyed batches and collection-update APIs already provide useful boundaries. The work is broader than a filename change because implicit configuration and knowledge identity cross those boundaries. A global active database variable would leave pending/background work and mixed-note operations unsafe.

The following are **proposals**, each intended as a separate reviewable change with regression evidence:

1. **Preserve the established baseline before production changes.** The core and full suites now pass in the isolated Linux environment above, and the core run required no model downloads. Turn that setup into maintained developer instructions and a reviewed package/resource lock in a later task. Retain the successful fixed seed for comparisons; validate additional supported runtimes separately. Do not link the development add-on to a real profile.
2. **Characterize the uncovered contracts.** Add tests for card-free CSV knowledge across repeated/full Recalc, file removal/import disablement, incomplete exports, equal `Morpheme` objects with different intervals, and tagged-filter matching. Include automatic-known-tag feedback and empty/failed analyzer results. Establish current behavior before selecting changes; fix only the behavior required by the next step.
3. **Make database context explicit with unchanged legacy defaults.** Reuse the existing constructor parameter; pass an immutable per-operation context or DB factory through Recalc, seen helpers and maintenance callbacks. Retain the legacy default only at the compatibility entry boundary. Test that background work retains its original path and reset/rebuild touches only that path. Do not store a live SQLite connection in a cross-thread context.
4. **Introduce stable workspace identity and one ownership resolver.** Persist ID, language, analyzer configuration and storage paths. Map filters to IDs; detect actual conflicting note assignments, including sibling cards, before any write. Keep overlapping filters inside one workspace compatible where possible. Test disjoint tag filters sharing one note type and conflicting filters targeting different workspaces. Do not infer identity from language or model name.
5. **Close consumer and cache gaps before calling isolation complete.** Route every consumer in section 4, capturing selection before a `QueryOp`. Remove/fix the status-cache collision; scope names, translation data and knowledge snapshots. Test identical lemma strings with opposite knowledge in two workspaces through Recalc, review skipping, highlighting, statistics, imports/exports and reset. Capture backups before enabling an experimental migration.
6. **Establish authoritative external classifications before external writes.** Decide known/unknown precedence, including manual unknown versus imported/review/tag evidence. Preserve explicit unknown separately from absence. Keep the current effective interval index rebuildable and union authoritative positive evidence into it, with an explicit override policy. Prove classifications with no cards survive cache reset, schema/model changes and repeated Recalc; export/import must round-trip all authoritative entries. Existing CSV sources can remain supported.
7. **Prototype migration on copies only.** Inventory the old DB, config, manual/automatic tags, imports and card assignments. Rebuild derived mappings per resolved workspace; require explicit assignment of ambiguous imported words. Do not copy all mixed-profile knowledge into every database. Verify IDs, full review history and scheduler properties before/after. Retain the original files and a recoverable migration record.
8. **Run M2 independently, then add M4's thin adapter.** Prototype original-text token/offset handling, normalization and Greek accuracy outside Anki with fake-analyzer unit tests plus separately pinned real-model fixtures. Preserve upstream adapters. Extend batch/cache identities with backend/model/configuration versions; reject failed/incomplete output. Decide direct imports versus a persistent worker from measured compatibility, not installation-directory names.

Steps 3–7 are incremental M3 work, not authorization to implement them in this audit. Preserve upstream scoring and Anki scheduling. Reference cards and adaptive definitions can wait: M6 should add a separate consumer after effective knowledge is established, and prevent definition fields from entering read-filter evidence or priority maps. Currently any configured field can be read, and multiple fields can union their vocabulary; no semantic definition-field exclusion exists.

## 8. Proposed documentation clarifications and unresolved gates

No architecture or roadmap edits were made. Recommended clarifications for owner review:

| Intended-design question | Audit evidence and proposed resolution |
| --- | --- |
| M3 “make database paths explicit/configurable” | Explicit constructor path already exists; describe the task as propagating workspace context to production callers and associated file/config paths |
| Reuse upstream imported-known persistence | Reuse CSVs as durable additive sources, but document reimport dependency and incomplete export; add authoritative classifications before a writable vocabulary API |
| Cache identity | Add backend/model/version/config identity and knowledge-safe caches; include same-language workspaces in isolation acceptance tests |
| Workspace migration from assigned notes | Account for automatic-known tags carrying previous mixed-database conclusions; retain ambiguous evidence for review rather than silently trusting or discarding it |
| Runtime isolation | Treat installation venvs and analysis-process isolation as separate mechanisms; upstream only supplies the former for spaCy/CAMeL |
| M1 completion | The Linux core/full baseline now passes; retain the documented runtime limits and review the audit before changing roadmap checkboxes |

Unresolved, ordered by when they block work:

1. How should the now-passing Linux environment and exact resources be locked and maintained, and which additional packaged/platform runtimes can be supported? Core/backend counts and resource versions are established above; broader runtime claims remain open.
2. What is the effective classification precedence, especially explicit unknown versus automatic-known tags, manual sentence-known tags, imports and review evidence? What exactly is preserved by “reset database” once classifications exist?
3. Where will authoritative classifications and migration metadata live, and how will essential data be exported/backed up without card mappings?
4. How should users explicitly select a workspace for imports, generators and mixed browser selections, while reviewer operations route deterministically from the current note?
5. How should a failed/interrupted workspace run affect publication of card/note updates and status displays? Which Anki thread/operation constraints apply on the supported runtime, and how are concurrent readers/writers serialized?
6. How accurate are the intended Greek models on representative texts with preserved diacritics/case? Modern Greek's existing upstream fixtures pass in the Python/Anki package stack above, but unknown-language pipe pruning and upstream lowercasing require separate experiments; no Ancient Greek or standalone lang-analyze backend was tested here.
7. What cold/warm performance and memory costs result from two workspaces, model sharing, large CSVs and full rebuilds? No benchmark was run.
8. Which companion dictionaries/models/corpora may be redistributed, and what supported packaging matrix can bootstrap them? Source license notices alone do not settle artifact licensing or distribution support.

## Appendix A: reproducible dependency-free probes

These probes execute selected unmodified class/function AST nodes from the audited source with postponed annotations, dummy `mw` state and an in-memory SQLite database. They intentionally bypass Anki imports and hooks. They verify the SQL/knowledge/cache mechanics only, not a full Recalc or GUI execution. Run from the umbrella root; nothing is written to a collection or project file:

```python
import ast
import functools
import sqlite3
from pathlib import Path
from types import SimpleNamespace

root = Path("components/anki-morphs/ankimorphs")
ns = dict(functools=functools, sqlite3=sqlite3, Path=Path,
          mw=SimpleNamespace(pm=object()),
          ankimorphs_globals=SimpleNamespace(
              STATUS_UNKNOWN="unknown", STATUS_LEARNING="learning",
              STATUS_KNOWN="known"))

def load_selected(path, names):
    tree = ast.parse(path.read_text())
    nodes = [ast.ImportFrom(module="__future__",
             names=[ast.alias(name="annotations")], level=0)]
    nodes += [n for n in tree.body
              if isinstance(n, (ast.ClassDef, ast.FunctionDef))
              and n.name in names]
    module = ast.fix_missing_locations(ast.Module(body=nodes, type_ignores=[]))
    exec(compile(module, str(path), "exec"), ns)

load_selected(root / "morpheme.py", {"Morpheme"})
load_selected(root / "ankimorphs_db.py", {"AnkiMorphsDB"})
load_selected(root / "recalc/caching.py", {
    "_get_morphs_from_minimum_format", "_deduplicate_morphs",
    "_update_learning_intervals", "_get_learning_intervals_of_lemmas"})
cfg = SimpleNamespace(interval_for_known_morphs=21, evaluate_morph_lemma=True)
with ns["AnkiMorphsDB"](Path(":memory:")) as db:
    db.create_all_tables()
    print("foreign_keys:", db.con.execute("PRAGMA foreign_keys").fetchone()[0])
    for i in range(2):
        rows = db.get_morphs_with_highest_intervals()
        rows += ns["_get_morphs_from_minimum_format"](
            cfg, [["external-only"]], 0)
        rows = ns["_deduplicate_morphs"](rows)
        ns["_update_learning_intervals"](cfg, rows)
        db.replace_morph_table(rows)
        print("card-free rebuild", i + 1,
              db.get_all_highest_lemma_learning_intervals())
    print("export:", db.get_known_lemmas_with_count(21))
    db.replace_morph_table(db.get_morphs_with_highest_intervals())
    print("without source:", db.get_all_highest_lemma_learning_intervals())
M = ns["Morpheme"]
M.get_learning_status.cache_clear()
known = M("shared", "shared", highest_lemma_learning_interval=21,
          highest_inflection_learning_interval=21)
unknown = M("shared", "shared", highest_lemma_learning_interval=0,
            highest_inflection_learning_interval=0)
print("equal:", known == unknown)
print("statuses:", known.get_learning_status(False, 21),
      unknown.get_learning_status(False, 21))
M.get_learning_status.cache_clear()
print("after clear:", unknown.get_learning_status(False, 21))
```

Observed results: five expected tables; foreign keys `0`; both card-free rebuilds returned `{'external-only': 21}`; export returned `[]`; rebuilding without source returned `{}`; equal objects returned `known known`; the unknown object returned `unknown` after clearing the cache.


## Appendix B: resolved Linux package environment

The following `uv pip freeze` output records all 174 installed packages after model/CAMeL provisioning. It preserves transitive versions absent from upstream's direct requirements; it is an observation of this run, not a component lockfile or portable packaging commitment. For replay, extract the block into a requirements file in a new disposable Python 3.13 environment. Install `torch==2.15.0+cpu` first from `https://download.pytorch.org/whl/cpu`, then install this complete list using the normal package index. Provision the CAMeL resources separately with the three individual `camel_tools.cli.camel_data --install morphology-db-...` commands from the upstream setup script, using a pre-created `CAMELTOOLS_DATA` directory and checking the recorded resource hashes. The 24 spaCy wheel URLs below already fix model versions.

<details>
<summary>Complete resolved package list</summary>

```text
anki==26.8.1
annotated-doc==0.0.7
annotated-types==0.8.0
anyio==4.16.0
aqt==26.8.1
asgiref==3.13.0
astroid==4.0.4
attrs==26.1.0
beautifulsoup4==4.15.0
black==26.5.1
blinker==1.9.0
blis==1.3.4
ca-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/ca_core_news_sm-3.8.0/ca_core_news_sm-3.8.0-py3-none-any.whl
cachetools==8.0.5
camel-kenlm==2026.2.7
camel-tools==1.6.0
catalogue==2.0.10
certifi==2026.11.20
cfgv==3.5.0
charset-normalizer==3.5.3
click==8.5.1
cloudpathlib==0.26.0
cloudpickle==3.1.3
confection==1.3.4
coverage==7.18.0
csv-diff==1.2
cymem==2.0.16
da-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/da_core_news_sm-3.8.0/da_core_news_sm-3.8.0-py3-none-any.whl
dawg2-python==0.9.0
de-core-news-md @ https://github.com/explosion/spacy-models/releases/download/de_core_news_md-3.8.0/de_core_news_md-3.8.0-py3-none-any.whl
decorator==5.3.2
dictdiffer==0.10.0
dill==0.4.1
distlib==0.4.4
distro==1.9.0
docopt==0.6.2
editdistance==0.8.1
el-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/el_core_news_sm-3.8.0/el_core_news_sm-3.8.0-py3-none-any.whl
emoji==2.16.0
en-core-web-sm @ https://github.com/explosion/spacy-models/releases/download/en_core_web_sm-3.8.0/en_core_web_sm-3.8.0-py3-none-any.whl
es-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/es_core_news_sm-3.8.0/es_core_news_sm-3.8.0-py3-none-any.whl
fi-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/fi_core_news_sm-3.8.0/fi_core_news_sm-3.8.0-py3-none-any.whl
filelock==4.4.1
flask==3.1.3
fr-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/fr_core_news_sm-3.8.0/fr_core_news_sm-3.8.0-py3-none-any.whl
fsspec==2026.9.0
future==1.0.0
h11==0.16.0
hf-xet==1.8.2
hr-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/hr_core_news_sm-3.8.0/hr_core_news_sm-3.8.0-py3-none-any.whl
httpcore==1.0.9
httpcore2==2.18.1
httpx==0.29.0
httpx2==2.18.1
huggingface-hub==2.6.0
identify==2.6.20
idna==3.21
iniconfig==2.3.1
isort==9.0.2
it-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/it_core_news_sm-3.8.0/it_core_news_sm-3.8.0-py3-none-any.whl
itsdangerous==2.2.0
ja-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/ja_core_news_sm-3.8.0/ja_core_news_sm-3.8.0-py3-none-any.whl
jinja2==3.1.6
joblib==1.6.0
jsonschema==4.26.0
jsonschema-specifications==2025.9.1
kernels==0.19.1
ko-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/ko_core_news_sm-3.8.0/ko_core_news_sm-3.8.0-py3-none-any.whl
lt-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/lt_core_news_sm-3.8.0/lt_core_news_sm-3.8.0-py3-none-any.whl
markdown==3.11.4
markdown-it-py==4.3.0
markupsafe==3.0.4
mccabe==0.7.0
mdurl==0.1.2
mk-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/mk_core_news_sm-3.8.0/mk_core_news_sm-3.8.0-py3-none-any.whl
mpmath==1.3.0
muddler==0.1.3
murmurhash==1.0.16
mypy-extensions==1.2.0
narwhals==2.31.0
nb-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/nb_core_news_sm-3.8.0/nb_core_news_sm-3.8.0-py3-none-any.whl
networkx==3.7
nl-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/nl_core_news_sm-3.8.0/nl_core_news_sm-3.8.0-py3-none-any.whl
nodeenv==1.12.0
numpy==2.5.5
orjson==3.13.0
packaging==26.4
pandas==3.1.2
pathspec==1.1.1
pl-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/pl_core_news_sm-3.8.0/pl_core_news_sm-3.8.0-py3-none-any.whl
platformdirs==4.14.10
pluggy==1.7.0
pre-commit==4.6.2
preshed==3.0.16
protobuf==7.36.2
pt-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/pt_core_news_sm-3.8.0/pt_core_news_sm-3.8.0-py3-none-any.whl
pydantic==2.14.4
pydantic-core==2.50.5
pygments==2.21.0
pylint==4.0.8
pymorphy3==2.0.6
pymorphy3-dicts-ru==2.4.417150.4580142
pymorphy3-dicts-uk==2.4.1.1.1663094765
pyqt6==6.6.1
pyqt6-qt6==6.6.1
pyqt6-sip==13.6.0
pyqt6-webengine==6.6.0
pyqt6-webengine-qt6==6.6.0
pyrsistent==0.20.0
pysocks==1.7.1
pytest==9.1.1
pytest-cov==7.1.0
pytest-env==1.7.1
pytest-expect==1.1.0
pytest-qt==4.5.0
pytest-randomly==5.0.0
pytest-sugar==1.1.1
pytest-xvfb==3.1.1
python-dateutil==4.0.0
python-discovery==1.9.11
python-dotenv==1.2.4
pytokens==0.4.1
pyvirtualdisplay==3.0
pyyaml==6.0.4
referencing==0.37.0
regex==2026.12.8
requests==2.34.2
rich==15.0.0
ro-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/ro_core_news_sm-3.8.0/ro_core_news_sm-3.8.0-py3-none-any.whl
rpds-py==2026.9.1
ru-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/ru_core_news_sm-3.8.0/ru_core_news_sm-3.8.0-py3-none-any.whl
safetensors==0.8.0
scikit-learn==1.9.1
scipy==1.18.1
send2trash==2.2.0
setuptools==84.2.1
shellingham==1.5.4
six==1.17.0
sl-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/sl_core_news_sm-3.8.0/sl_core_news_sm-3.8.0-py3-none-any.whl
smart-open==10.0.3
soupsieve==4.1.4
spacy==3.8.16
spacy-legacy==3.0.12
spacy-loggers==1.0.5
spacy-pkuseg==1.0.2
srsly==2.5.6
sudachidict-core==20261015
sudachipy==0.7.0
sv-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/sv_core_news_sm-3.8.0/sv_core_news_sm-3.8.0-py3-none-any.whl
sympy==1.14.0
tabulate==0.10.0
termcolor==3.4.0
thinc==8.3.14
threadpoolctl==3.8.0
tokenizers==0.23.3
tomlkit==0.15.3
torch==2.15.0+cpu
tqdm==4.70.1
transformers==5.27.0
truststore==0.10.5
typer==0.29.3
typing-extensions==4.16.0
typing-inspection==0.4.5
tzdata==2026.6
u-msgpack-python==2.9.0
uk-core-news-sm @ https://github.com/explosion/spacy-models/releases/download/uk_core_news_sm-3.8.0/uk_core_news_sm-3.8.0-py3-none-any.whl
urllib3==2.8.0
virtualenv==21.17.0
waitress==3.0.2
wasabi==1.1.3
weasel==1.0.1
werkzeug==3.1.9
wrapt==2.5.2
zh-core-web-sm @ https://github.com/explosion/spacy-models/releases/download/zh_core_web_sm-3.8.0/zh_core_web_sm-3.8.0-py3-none-any.whl
```

</details>

[globals]: ../../components/anki-morphs/ankimorphs/ankimorphs_globals.py
[morpheme]: ../../components/anki-morphs/ankimorphs/morpheme.py
[db]: ../../components/anki-morphs/ankimorphs/ankimorphs_db.py
[entry]: ../../components/anki-morphs/ankimorphs/__init__.py
[config]: ../../components/anki-morphs/ankimorphs/ankimorphs_config.py
[extra-settings]: ../../components/anki-morphs/ankimorphs/extra_settings/ankimorphs_extra_settings.py
[db-docs]: ../../components/anki-morphs/docs/src/developer_guide/databases.md
[recalc]: ../../components/anki-morphs/ankimorphs/recalc/recalc_main.py
[caching]: ../../components/anki-morphs/ankimorphs/recalc/caching.py
[anki-data]: ../../components/anki-morphs/ankimorphs/recalc/anki_data_utils.py
[metrics]: ../../components/anki-morphs/ankimorphs/recalc/card_morphs_metrics.py
[score]: ../../components/anki-morphs/ankimorphs/recalc/card_score.py
[tags]: ../../components/anki-morphs/ankimorphs/tags_and_queue_utils.py
[extra-fields]: ../../components/anki-morphs/ankimorphs/recalc/extra_field_utils.py
[review]: ../../components/anki-morphs/ankimorphs/reviewing_utils.py
[exporter]: ../../components/anki-morphs/ankimorphs/known_morphs_exporter.py
[browser]: ../../components/anki-morphs/ankimorphs/browser_utils.py
[jit]: ../../components/anki-morphs/ankimorphs/highlighting/highlight_just_in_time.py
[toolbar]: ../../components/anki-morphs/ankimorphs/toolbar_stats.py
[readability]: ../../components/anki-morphs/ankimorphs/generators/readability_report_generator.py
[generators]: ../../components/anki-morphs/ankimorphs/generators/generators_utils.py
[study-plan]: ../../components/anki-morphs/ankimorphs/generators/study_plan_generator.py
[progress-window]: ../../components/anki-morphs/ankimorphs/progression/progression_window.py
[progress-utils]: ../../components/anki-morphs/ankimorphs/progression/progression_utils.py
[priority]: ../../components/anki-morphs/ankimorphs/morph_priority_utils.py
[priority-generator]: ../../components/anki-morphs/ankimorphs/generators/priority_file_generator.py
[names]: ../../components/anki-morphs/ankimorphs/name_file_utils.py
[preprocessing]: ../../components/anki-morphs/ankimorphs/text_preprocessing.py
[morphemizer]: ../../components/anki-morphs/ankimorphs/morphemizers/morphemizer.py
[registry]: ../../components/anki-morphs/ankimorphs/morphemizers/morphemizer_utils.py
[spacy-morph]: ../../components/anki-morphs/ankimorphs/morphemizers/spacy_morphemizer.py
[spacy]: ../../components/anki-morphs/ankimorphs/morphemizers/spacy_wrapper.py
[mecab-morph]: ../../components/anki-morphs/ankimorphs/morphemizers/mecab_morphemizer.py
[mecab]: ../../components/anki-morphs/ankimorphs/morphemizers/mecab_wrapper.py
[jieba-morph]: ../../components/anki-morphs/ankimorphs/morphemizers/jieba_morphemizer.py
[jieba]: ../../components/anki-morphs/ankimorphs/morphemizers/jieba_wrapper.py
[camel-morph]: ../../components/anki-morphs/ankimorphs/morphemizers/camel_morphemizer.py
[camel]: ../../components/anki-morphs/ankimorphs/morphemizers/camel_wrapper.py
[fake-env]: ../../components/anki-morphs/test/fake_environment_module.py
[incremental-tests]: ../../components/anki-morphs/test/tests/incremental_caching_test.py
[requirements]: ../../components/anki-morphs/requirements.txt
[ci]: ../../components/anki-morphs/.github/workflows/build.yml
[setup-spacy]: ../../components/anki-morphs/setup-spacy-models.sh
[setup-camel]: ../../components/anki-morphs/setup-camel-packages.sh
[pyproject]: ../../components/anki-morphs/pyproject.toml
[precommit]: ../../components/anki-morphs/.pre-commit-config.yaml
[license]: ../../components/anki-morphs/LICENSE
[third-party]: ../../components/anki-morphs/LICENSE-3RD-PARTY.txt
