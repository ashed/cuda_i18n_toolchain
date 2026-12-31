# cuda_i18n_toolchain

## history

Development history reconstructed on 2026-12-31 from:

- `dev_notes/refactoring_readme_en.md` — the “why” of the total refactor
  (11 numbered changes, bug table, known limitations);
- `dev_notes/Summary_Refactoring_cuda_i18n_toolchain_beta1-refactor.md`
  (2026-11-06--22:24:07) — delivery summary of that refactor;
- corroborating artefacts in `cuda_i18n_toolchain_orig/`: `beta1/`
  (pre-refactor snapshot), `beta1-refactored/` (refactor output),
  `dev_notes/cuda_i18n_toolchain-compress.md` and
  `cuda_i18n_toolchain-summary.md` (analysis base), per-tool notes,
  dependency-graph schemas `02-01`…`02-04`, and file timestamps.

Entries are chronological. Claims made at delivery time are marked as
such; §“Verification discrepancy” records where a later re-check
(2026-12-31, `docs/ANALYSIS_REPORT.md`) disagreed with them.

---

## 2026-09-10--20:50:04

+ initial release.

  Genesis (AI-assisted build, iterated the same evening — numerous
  `__init__*.bad/.off` variants preserved under `swapped/`):

  - Goal: put the GNU gettext toolchain — `msgfmt` (PO→MO), `msgmerge`
    (POT→PO), `pygettext`/`xgettext` (source→POT) — into the CudaText
    menu **Plugins → i18n-Toolchain**, with plugin i18n (`.pot` template +
    ru_RU `.po`) and bilingual EN/RU comments.
  - Failed first attempts at menu registration: `app.add_menu_cmd()`,
    `app.menu_proc(MENU_ADD)`, `app.add_menu()` — none exist. Root cause:
    CudaText registers plugin menu items **declaratively** via
    `install.inf` `[itemN]` sections (`section=commands`,
    `caption=i18n-Toolchain\…`, `method=…`); `__init__.py` only supplies
    `class Command` with methods of those names.
  - Extraction failed next: `sys.executable` inside CudaText is the
    editor binary, so `subprocess.run([sys.executable, "pygettext.py"])`
    fed the script to the editor as text. Solution — a 3-tier strategy:
    1. external Python via `find_python()` (`shutil.which`) → subprocess;
    2. in-process `importlib.import_module("pygettext")` + `main()` with
       patched `sys.argv`/`stdout`;
    3. AST fallback (`ast.parse` + `_collect_messages`), always available
       and already plural-correct.
  - Vendored CPython tools alongside the monolith `__init__.py`:
    `pygettext.py` (extractor), `msgfmt.py` (compiler), plus a stdlib
    copy `gettext.py` and the `makelocalealias.py` maintenance script —
    the latter two never imported at runtime (dead code, see 2026-11-06).
  - First shape: 6 files (4 runtime + 2 dead), 4 menu commands —
    `cmd_create_pot`, `cmd_update_po`, `cmd_merge_po`, `cmd_compile_mo`.
    Early readme still described direct external `xgettext`/`msgmerge`/
    `msgfmt` binaries; that was superseded by the bundled tools above.

---

## 2026-09-11--00:34:49

+ refactoring, linting.

  First refactoring round (`beta1/` snapshot; per-tool notes written the
  same night: `pygettext_notes.md` 23:53, `msgfmt_notes.md` 00:02,
  `makelocalealias_notes.md` 00:07, `gettext_notes.md` 00:25):

  - Pylint cleanup of all five `.py` files to 0 warnings over many
    rounds: wildcard-import removal, snake_case renames, docstrings,
    f-strings, `Options` class + `__init__` in `pygettext.py`,
    `locale` → `locale_module` and `__main__` body → `main()` in
    `makelocalealias.py`, `msgfmt` variables initialised before the loop
    (E0601). The largest file, the stdlib-copy `gettext.py` (50+
    warnings), needed docstrings throughout and
    `# pylint: disable-next=exec-used` before its `c2py()` `exec(...)`
    (a disable on the closing line of a multi-line call does not work —
    pylint reports on the first line).
  - Three reported bugs fixed in this round:
    1. `_translate`/`_ngettext` missing from the `-k` flags →
       added to `GETTEXT_KEYWORDS`;
    2. `name == ("ngettext", "_ngettext")` compared `str` to `tuple` →
       `name in (...)`;
    3. `pygettext` exiting 0 with 0 entries blocked the AST fallback →
       `_count_entries() > 0` barrier in `extract_pot()`.

---

## 2026-09-13--12:18:35

+ recorded TODO (not a release): POT/PO header dates must be real.

  `dev_notes/2026-09-13-12-17-44.todo`: `POT-Creation-Date` and
  `PO-Revision-Date` must carry the current date/time instead of the
  `YEAR-MO-DA HO:MI+ZONE` placeholders shipped by GNU templates.
  (Later state: `_pot.write_pot()` stamps `POT-Creation-Date` with
  `time.strftime(...)`; `PO-Revision-Date` remains a placeholder.)

---

## 2026-10-01--21:09:00

+ i18n artefacts and design consultation; `beta1` frozen.

  - Russian catalogue produced: `lang/cuda_i18n_toolchain.pot`,
    `lang/ru_RU/cuda_i18n_toolchain.po` (and a compiled `.mo`, 2026-09-25);
    sample `tests/test_python_i18n_20261001.py/.pot` added 2026-10-01.
  - A long external consultation on the CudaText plugin API / gettext
    integration was saved as `dev_notes/cuda_i18n_toolchain-deepseek.md`
    (2026-10-01--21:09).
  - 2026-10-02--13:11: last pre-refactor `beta1/__init__.py`
    (25,563 bytes, monolith) — the baseline for the November refactor.
    `orig_old/` keeps an earlier monolith snapshot (2026-09-25).

---

## 2026-11-06--15:09:00

+ analysis and documentation of `beta1` (pre-refactor audit).

  - Dependency/data-flow analysis written (`cuda_i18n_toolchain-analyzis.md`,
    15:09) and converted from ASCII to Mermaid as numbered schemas
    `02-01` (host→`install.inf`→`Command`), `02-02` (function level inside
    `__init__.py`), `02-03` (inter-module imports), `02-04` (“Create POT”
    data flow), rendered to `.png`/`.svg` (15:03–20:35) after discovering
    `cuda_mermaid` (quickjs) label constraints (no HTML entities, Unicode
    arrows or bracket syntax in labels; `<br/>`, short IDs, quoted labels).
  - Condensed into `cuda_i18n_toolchain-compress.md` /
    `cuda_i18n_toolchain-summary.md` (20:20), which became the **analysis
    base for the refactor**. It identified 4 known issues:
    1. `gettext.py` shadows stdlib after `sys.path.insert(0, PLUGIN_DIR)`
       (path never restored in `_run_module_main`);
    2. `_count_entries` line-scanner misses multi-line `msgid ""`
       continuations (valid 1st-strategy templates rejected, false
       “0 entries” failures);
    3. `msgmerge` has no fallback — merge hard-requires system GNU
       gettext (fails on bare Windows);
    4. external/in-process tool logic duplicated between the pygettext
       and msgfmt paths (fixes applied to one path missed the other).
  - A Word status document (`CudaText_i18n_Toolchain_Status.docx`) was
    produced from the same analysis.

---

## 2026-11-06--23:32:39

+ total refactoring, linting, documentation.

  The beta1→beta1-refactored rewrite (`beta1-refactored/`), commissioned
  2026-11-06--20:49:23 as “use `cuda_i18n_toolchain-compress.md` as the
  analysis base”. Scope per `refactoring_readme_en.md`: **no new
  features** — the same four menu commands — only removal of four latent
  bug classes: stdlib shadowing, silent plural data loss, false failures
  from the entry counter, and the hard GNU-gettext dependency.

  ### Research (12 DeepResearch steps, before any code)

  - `wiki.freepascal.org` blocked by Anubis PoW → worked around via
    GitHub mirrors (`wiki.lazarus.freepascal.org`, `unxed/fpwiki`);
    CudaText repo confirmed to have no `py/` folder (host-side helpers
    such as `cudax_lib` are conventions, not vendored sources).
  - **Confirmed (PyMOTW): `pygettext` cannot emit `msgid_plural` blocks
    even with `-k ngettext`** → the AST extractor, the only
    plural-correct strategy, must run first.
  - Canonical `get_translation` (Alexey-T/CudaText#2901): searches
    `APP_DIR_DATA/langpy` then `<plug_dir>/lang`, language from
    `app.app_proc(PROC_GET_LANG)` — not `LANGUAGE`/`LANG`.
  - `xgettext` does not support f-strings as msgid, but `ast.walk` still
    descends into `FormattedValue`, so `f"{_('inner')}"` extracts fine.
  - Pylint `too-many-branches` is properly fixed by a dispatch table,
    not by suppressions; `sys.path.insert(0, …)` identified as the
    shadowing root cause.

  ### Implementation (files timestamped 20:54–22:12)

  Monolith `__init__.py` (~700 lines) split into a thin dispatcher plus
  four single-responsibility modules; `msgfmt.py` rewritten:

  - `__init__.py` — `Command` handlers + extraction dispatcher only
    (claimed 250 lines; 292 as now installed), `sys.path.append()` of
    the plugin dir before sibling imports;
  - `_pot.py` — AST extractor (`SINGULAR_CALLS`/`PLURAL_CALLS`), POT
    writer, structural reader (`iter_entries`/`count_entries`);
  - `_po.py` — merge (`msgmerge` → pure-Python) + MO compilation;
  - `_proc.py` — `find_python()`, the single `run_tool()`,
    `plugin_path()` context manager;
  - `_i18n.py` — self-translation `cudax_lib` → local dual-dir → identity;
  - `msgfmt.py` — rewritten: `_KEYWORDS` + `_HANDLERS` dispatch table,
    `PoParser.parse_po()` returns a fresh catalogue (no module-level
    `MESSAGES` accumulator), public `write_mo()` for in-process use;
  - `install.inf`, `compile_po2mo.sh`, `.pylintrc`, `readme.md`,
    `tests/test_toolchain.py`, `lang/ru_RU/…` Russian translation.

  ### The 10 architectural changes (`refactoring_readme_en.md` §1–§11)

  1. **Dead code removed** — `gettext.py` (shadowed stdlib for the whole
     editor session after the first extraction) and
     `makelocalealias.py` deleted from the plugin root.
  2. **`sys.path` hygiene** — `plugin_path()` appends (never `insert(0)`)
     and, on exit, restores `sys.path` **and evicts** plugin-imported
     modules from `sys.modules` (kills both shadowing and cross-call
     state leakage in `pygettext`/`msgfmt` accumulators).
  3. **AST is Strategy 1**, `pygettext.py` demoted to an optional
     fallback (extraction order inverted from pygettext→in-process→AST;
     the plugin is fully functional without the file).
  4. **Plural-correct POT** — `msgid`+`msgid_plural` with two
     `msgstr[]` slots and a `Plural-Forms: nplurals=INTEGER; …`
     placeholder header (was a single `msgstr[0]` and no header, which
     `msgfmt` rejects / `ngettext` fall-through).
  5. **Structural entry counting** — `_pot.iter_entries()` state machine
     assembles multi-line `msgid`/`msgid_plural` and understands
     `msgctxt`; replaces the line scanner that counted multi-line
     entries as 0. Also removes the old double `pygettext` execution:
     `run_tool()` makes exactly one external + one in-process attempt.
  6. **Pure-Python merge fallback** — `_merge_with_msgmerge()` preferred
     (fuzzy flags, `#~` obsolete markers, locations); `_merge_pure()`
     keeps existing blocks verbatim, appends new template entries
     untranslated, keeps orphans. Documented limits: no fuzzy marking,
     drops `#~` blocks.
  7. **`msgfmt.py` stateless + dispatch table** — fresh catalogue per
     `parse_po()`; the `too-many-branches` suppression deleted.
  8. **One tool runner** — both `pygettext` and `msgfmt` go through
     `_proc.run_tool(script, argv, output_path)` (existence check →
     external interpreter → in-process `main()` → combined errors);
     the duplicated external/in-process logic is gone.
  9. **`get_translation` matches the host** — `cudax_lib` first, else
     dual-directory search (`langpy/<lang>/LC_MESSAGES/` →
     `lang/<lang>/LC_MESSAGES/`), language via `PROC_GET_LANG`,
     identity function as last resort (never raises).
  10. **Non-blocking success feedback** — `_report_ok()` →
       `app.msg_status()` (status bar, `msg_box` fallback); errors
       still modal (`msg_box`).

  The three September bugs were re-verified in this pass: `-k` flags via
  `GETTEXT_KEYWORDS`, `in`-tuple membership for plural calls, and the
  entry-count barrier now structural instead of line-based.

  ### Lint fixes encountered during the rewrite

  - `E0015`/`W0012` (config): `.pylintrc` stripped to options valid in
    both pylint 2.x and 3.x; run with `--rcfile=.pylintrc` (checked with
    pylint 2.16.2 / astroid 2.14.2 / Python 3.11.2).
  - `E0401` + `C0413` on sibling imports: local
    `disable=import-error, wrong-import-position` around the post-`sys.path`
    import block (pylint cannot see the runtime path setup).
  - `R0914` (too-many-locals) in `_merge_pure` → split into
    `_read_blocks`/`_compute_merged`/`_write_lines`; `_run_external`
    extracted from `run_tool`.
  - `C0103`: variable `ok` renamed to `success` (10 sites).
  - `E0601` — a **real** `NameError`: `module_name` used before
    assignment on one `run_tool` path → computed once at the top.

  ### Delivery claims and documentation (22:24–23:41)

  - Claimed verification at delivery: `pylint … *.py tests/*.py` →
    **10.00/10**; `python -m unittest discover -s tests -v` →
    **18 passed** (see discrepancy note below).
  - Russian translation delivered with `Plural-Forms: nplurals=3`
    (Russian 3-form rule); `Source` → «исходного кода» (genitive, to
    pair with `%s files` → «Файлы %s»).
  - Bilingual manual `docs/DOCUMENTATION.md` written (22:58), refactor
    rationale in `readme/refactoring-readme.md` (23:20, EN+RU;
    EN-only copy later in `dev_notes/refactoring_readme_en.md`,
    2026-12-29), this history entry appended (23:32), and context
    summaries saved (23:40–23:41).
  - Documented limitations carried over: pure merge marks no fuzzy
    entries; `install.inf` still declares `api=1.0.200` (raise only
    after checking the host API level); `pygettext.py` not bundled in
    the final archive (optional external file, reported as
    “not found (optional)”).

---

## 2026-12-26--18:47:00

+ repository setup notes.

  GitHub repository `ashed/cuda_i18n_toolchain` prepared (public, MIT,
  SHA-256): “Gettext toolchain for CudaText plugins and CudaLint
  sub-plugins: extract a .pot template, update a .po from source, merge
  a .pot into a .po, compile a .po into a .mo” (`dev_notes/repository-…md`);
  Markdown linting cache (`rumdl`) appears the same day.

---

## 2026-12-29--12:46:00

+ refactor notes finalised as standalone documents.

  `dev_notes/refactoring_readme_ru.md` (12:45) and
  `dev_notes/refactoring_readme_en.md` (12:46) — the per-change
  problem→fix rationale analysed for this history. Note their §1/§9
  statements (“both files are deleted”, “`pygettext.py` is not
  bundled”) describe the intended plugin root; copies of both tools
  still exist under `tools/` in the working tree.

---

## 2026-12-31--00:00:00

+ independent analysis of the installed plugin; history reconstructed.

  `docs/ANALYSIS_REPORT.md` (with workflow graph) re-audited the
  installed copy at `~/.config/cudatext/py/cuda_i18n_toolchain/`:

  - Confirmed by execution: **16 tests run, 13 passed, 3 failed** —
    all in `MsgfmtTest` (round-trip count 1≠2, fuzzy entry 0≠1,
    multi-line msgid untranslated). Root cause: the rewritten
    `PoParser.feed()` returns immediately after dispatching to a
    keyword handler and never parses the quoted literal on the same
    line, so single-line entries are lost (only continuations survive).
    This contradicts the delivery-time “18 passed” claim above.
  - Pylint re-check: **9.34/10**, not 10.00/10.
  - Layout drift vs. the delivery summary: Russian catalogue sits at
    `lang/ru_RU/cuda_i18n_toolchain.po` (no `LC_MESSAGES/`, no `.mo`),
    so `_i18n`’s documented lookup misses it; `tools/pygettext.py`
    is not found by `run_tool()` (which looks in the plugin root);
    `gettext.py`/`makelocalealias.py` survive under `tools/`;
    two `tools/*.sh` helpers have invalid `#! bin/bash` shebangs.
  - This `history.md` was expanded from the 3-line-per-entry stub to
    the present reconstruction. The bugs above remain open follow-ups;
    the November design (AST-first, structural counting, `run_tool`,
    `plugin_path`) itself was verified sound.
