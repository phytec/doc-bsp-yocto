# PHYTEC Yocto BSP documentation

These instructions apply to the entire repository. Read
[CONTRIBUTING.rst](CONTRIBUTING.rst) for project conventions and
[README.rst](README.rst) for build prerequisites.
Follow [.editorconfig](.editorconfig) and inspect a neighboring manual for the
same platform or release before editing.

## Find the right source

- Start at `source/index.rst` and follow the Sphinx `toctree` entries.
- `source/bsp/` contains BSP manuals organized by processor family and module.
  `source/release-notes/` contains release notes. `source/yocto/` contains
  versioned Yocto guides.
- `source/rauc/`, `source/security/`, and `source/coprocessor/` contain
  application manuals. `source/locale/` holds translations.
- `.rst` files are pages or indexes. Release pages often define substitutions
  and assemble shared `.rsti` fragments with `.. include::`. For examples, see
  `source/yocto/master.rst` and `source/bsp/imx8/peripherals/eeprom.rsti`.
- Add new pages to the appropriate `toctree`. For a new standalone PDF manual,
  also add an entry to `latex_documents` in `source/conf.py`.

## Edit shared content safely

- Before editing an include, find its consumers, including indirect includes.
  For example, run `git grep -n -F 'eeprom.rsti' -- source/` and trace the
  results back to the manuals. Check substitutions in each affected manual.
- Share content at the narrowest common scope: general, family, or module.
  Reuse existing includes and substitutions. If a command changes for a new
  release, preserve the old instructions in a more specific include or release
  page rather than changing every manual.
- Verify hardware values, commands, and release details against the relevant
  sources. Flag missing information instead of guessing.
- Keep changes focused. Avoid unrelated reformatting. Do not hand-edit build
  output or change translation catalogs unless the task calls for it.

## Write reStructuredText (`.rst` and `.rsti`)

- Use US English, three spaces per indentation level, and no tabs. Wrap prose
  at 80 characters. Long URLs and literal output may exceed that limit.
- Use matching `=` overlines and underlines for document titles. Underline
  successive section levels with `=`, `-`, `.`, then `~`. In included content,
  match the heading depth of the surrounding manual.
- Use Sphinx cross-references for internal links, not published URLs, so links
  follow the selected language. Preserve existing labels and use unique labels
  for new targets. For example:

  ```rst
  .. note::

     Complete :ref:`example-board-setup` before continuing.

  .. _example-board-setup:

  Board Setup
  ===========
  ```

- Use `.. code-block:: console` for shell sessions. Distinguish `host:~$` from
  `target:~$`. Use an untyped `.. code-block::` for bootloader sessions or
  literal output and a language such as `kconfig` for source examples.
- Define release-specific values in the including page. Enable substitutions
  explicitly in each code block that uses them:

  ```rst
  .. |yocto-branch| replace:: master

  .. code-block:: console
     :substitutions:

     host:~$ git branch --list |yocto-branch|
  ```

## Python and other files

- Follow [PEP 8](https://peps.python.org/pep-0008/) for Python code and
  [PEP 257](https://peps.python.org/pep-0257/) for docstrings. Use four spaces
  for Python indentation.
- Follow the [pip user guide](https://pip.pypa.io/en/stable/user_guide/) for
  dependency management. Use a virtual environment and the existing files in
  `requirements/` and `tox.ini` rather than relying on global packages.
- For other formats, follow their syntax and existing local conventions.
  EditorConfig defaults to four spaces, UTF-8, LF, a final newline, and no
  trailing whitespace.

## Validate changes

Run relevant commands from the repository root. For initial setup:

```sh
python3 -m venv env
. env/bin/activate
python -m pip install -r requirements/setup.txt
```

| Command | Purpose |
| --- | --- |
| `tox -e lint` | Check reStructuredText with doc8. |
| `tox -e spellcheck` | Check spelling under `source/`. |
| `tox -e html` | Build and serve HTML; stop with Ctrl+C. |
| `tox -e pdf` | Rebuild English and Chinese PDFs; requires LaTeX. |
| `tox -e intl` | Update translation catalogs and build both languages. |
| `scripts/check_filesize.sh` | Check file sizes. |
| `scripts/check_filenames.sh` | Check filenames. |
| `scripts/check_whitespaces_chars.sh` | Check whitespace and unwanted characters. |

For documentation edits, run lint and spellcheck, then inspect affected pages
in the HTML preview. Check multiple consumers of shared fragments. Run `intl`
only when catalog updates are intended. Review `git diff --check` and
`git status --short` before finishing. Report checks run and any skipped
checks.
