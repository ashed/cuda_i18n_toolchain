# CudaText i18n Toolchain

Author: ashed <ashed@github.com>
Plugin homepage: https://github.com/ashed/cuda_i18n_toolchain/
License: MIT

---

Gettext toolchain for CudaText plugins and CudaLint sub-plugins: extract a
`.pot` template, update a `.po` from source, merge a `.pot` into a `.po`,
compile a `.po` into a `.mo`.

## Menu commands

| Menu item | Handler | What it does |
| :--- | :--- | :--- |
| Create POT file | `cmd_create_pot` | Extract strings from the current editor file |
| Update PO from source | `cmd_update_po` | Extract + merge into an existing `.po` |
| Merge PO file | `cmd_merge_po` | Merge a `.pot` into a `.po` |
| Compile MO file | `cmd_compile_mo` | Compile a `.po` into a `.mo` |

## Recognised calls

Singular: `_()`, `gettext()`, `gettext_noop()`, `_translate()`
Plural: `ngettext()`, `_ngettext()`

The `_translate` / `_ngettext` aliases are required by CudaLint sub-plugins,
because the CudaLint host overwrites the bare `_` name in the shared globals
dict at runtime.

---

## What changed in this refactor

### 1. Dead code removed: `gettext.py`, `makelocalealias.py`

`gettext.py` was a copy of the standard library module. It was never
imported by the plugin — but it *did* shadow the real `gettext` module,
because the previous `_run_module_main()` inserted the plugin directory at
position 0 of `sys.path` and never restored it. Any later `import gettext`
in the CudaText process (including from other plugins) resolved to the
bundled copy.

`makelocalealias.py` was a CPython maintenance script with no runtime role.

Both files are gone. If you need `gettext` in plugin code, import it
normally — it now resolves to the standard library again.

### 2. `sys.path` is restored, and bundled modules are un-cached

`_proc.plugin_path()` is a context manager. On exit it removes the plugin
directory from `sys.path` **and** drops every module that was imported from
it out of `sys.modules`.

Two consequences:

- the plugin directory can never shadow a stdlib module for the rest of the session;
- bundled tools start with a clean accumulator on every call, so a second extraction cannot inherit the first one's state.

`sys.path.append()` is used instead of `sys.path.insert(0, ...)` — the
standard library must always win.

### 3. The AST extractor is now the primary strategy

`pygettext` recognises `ngettext` as a keyword but **does not emit
`msgid_plural` blocks**, even with `-k ngettext`.
Plural messages therefore either disappeared or degraded into two unrelated singular entries.
This is a documented pygettext limitation, not a missing command-line flag.

The built-in AST extractor emits correct plural entries, needs no external
interpreter, cannot fail on valid Python, and is faster. It runs first:

```txt
1. AST extractor    (always available)
2. pygettext.py     (optional fallback)
```

`pygettext.py` is now an **optional** file. The plugin works fully without
it. Copy it from `CPython/Tools/i18n/pygettext.py` if you want the extra
keyword coverage; `run_tool()` reports it as missing and moves on cleanly.

`pygettext` is still tried if present, because it picks up strings in
positions the AST walker deliberately ignores — but it is never allowed to
produce the final template unless the AST pass failed.

### 4. POT output is plural-correct

The old writer emitted a single `msgstr[0] ""` line for plural entries and
omitted the `Plural-Forms` header. Plural entries now get two `msgstr[]`
slots (the GNU `xgettext` convention for language-neutral templates) and the
header carries `Plural-Forms: nplurals=INTEGER; plural=EXPRESSION;`.

### 5. Entry counting is structural

`_count_entries()` used to scan for lines starting with `msgid ` and skip
`msgid ""`. A multi-line msgid (`msgid ""` followed by continuation strings)
was therefore counted as **zero** entries, so a perfectly valid template from
strategy 1 was rejected and the work fell through to the AST path.

`_pot.iter_entries()` is a small state machine over the file. It assembles
multi-line `msgid`/`msgid_plural` values, understands `msgctxt`, and is used
both by `count_entries()` and by the pure-Python merge.

### 6. `msgmerge` has a fallback

`Merge PO file` used to fail outright when GNU gettext was not installed.
`_po.merge_po()` now tries `msgmerge` first and falls back to
`_merge_pure()`, which:

- keeps existing entries **verbatim** (comments, formatting, `#~` aside);
- appends new template entries untranslated;
- keeps entries that are no longer in the template.

The fallback does **not** mark fuzzy entries and it drops obsolete `#~` blocks.
When `msgmerge` is available, it is always preferred.

### 7. One tool runner instead of two

The external/interpreter-then-in-process dance was duplicated between the
pygettext and msgfmt paths. Both now go through `_proc.run_tool()`, which
also owns interpreter discovery.

### 8. Duplicate work removed from `pygettext` runs

The extraction dispatcher used to run `pygettext` twice — once externally,
once in-process — with the two implementations drifting apart.
`run_tool()` performs exactly one external attempt and one in-process
attempt, and reports both failures together.

### 9. `get_translation` matches the host implementation

`_i18n.get_translation()` prefers `cudax_lib.get_translation()` when the
host provides it, and otherwise implements the documented lookup order:

```py
1. <app data>/langpy/<lang>/LC_MESSAGES/<domain>.mo
2. <plugin dir>/lang/<lang>/LC_MESSAGES/<domain>.mo
```

The active language comes from `app.app_proc(app.PROC_GET_LANG)` rather than from `LANGUAGE`/`LANG`, so it follows the editor's UI language.
A missing or broken catalogue degrades to an identity function — the plugin never fails because of translation.

### 10. Success feedback is non-blocking

Successful operations report on the status bar (`app.msg_status`).
Only errors open a modal dialog.
The previous version opened a modal dialog after every single extraction, which made the "Update PO from source" workflow painful.

---

## File layout

```uml
cuda_i18n_toolchain/
├── **init**.py       Command class + extraction dispatcher
├── _i18n.py          plugin self-translation helper
├── _proc.py          interpreter discovery, tool runner, sys.path hygiene
├── _pot.py           AST extractor, POT writer, structural .pot reader
├── _po.py            PO merge (msgmerge or pure) + MO compilation
├── msgfmt.py         bundled PO → MO compiler
├── install.inf       menu registration
├── compile_po2mo.sh  batch compile helper
├── readme.md         this file
└── tests/
└── test_toolchain.py
```

Optional, not shipped:

```py
pygettext.py    # copy it from CPython Tools/i18n if you want it
```

## Requirements

- CudaText with the Python API available (`cudatext` module).
- Nothing else. `msgfmt.py` is bundled, and the AST extractor is stdlib-only.
- Optional: `msgmerge` from GNU gettext for higher-quality merges;
- Optional: an external Python interpreter for the `pygettext` fallback.

## Testing

```sh
cd cuda_i18n_toolchain
python -m unittest discover -s tests -v
```

The suite covers alias collection, plural emission, escaping, multi-line
`msgid` counting, the pure merge, and a full `.po` → `.mo` round-trip read
back through the standard library's `gettext`.

## Translation low-level workflow

```sh
# 1. Extract a template from a source file
python msgfmt.py --version    # sanity check the bundled tools

# 2. Create the directory layout and copy template to preferrable language directory as .po file
mkdir -p lang/ru_RU/LC_MESSAGES
cp my_plugin.pot lang/ru_RU/LC_MESSAGES/my_plugin.po

#3. Translate .po file to preferrable language 

# 4. Compile .po file to .mo file
python msgfmt.py -o lang/ru_RU/LC_MESSAGES/my_plugin.mo \
lang/ru_RU/LC_MESSAGES/my_plugin.po
```

Inside CudaText the same steps are available from:
**Plugins → i18n-Toolchain**.

You can see it in commands names in install.inf

1. Create
caption=i18n-Toolchain\Create POT file
method=cmd_create_pot

2. Update
caption=i18n-Toolchain\Update PO from source
method=cmd_update_po

3. Merge
caption=i18n-Toolchain\Merge PO file
method=cmd_merge_po

4. Compile
caption=i18n-Toolchain\Compile MO file
method=cmd_compile_mo

---

## Known limitations

- `pygettext` cannot emit plural entries; that is why it is no longer the
primary strategy.
- The pure-Python merge does not produce fuzzy flags. Install GNU gettext if
you rely on them.
