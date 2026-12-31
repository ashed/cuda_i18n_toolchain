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
