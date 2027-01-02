# Repository guide

Project facts for `abuzucom/Traktor-Bridge`. `AGENTS.md` holds the policy.

## Commands

### Install

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.lock
```

Windows activation:

```powershell
.venv\Scripts\activate
```

### Run

```bash
python main.py
```

### Test

```bash
python -B -m unittest discover -s tests -v
```

### Static verification

```bash
python -c "import ast; from pathlib import Path; files=['main.py','version.py']; [ast.parse(Path(f).read_text(encoding='utf-8'), filename=f) for f in files]"
git diff --check
python scripts/sync.py --check
```

There is no project-wide linter or type checker configured yet. Do not claim
that Pylint, mypy, or pytest are required until the project defines them.

## Do not touch

- `__pycache__/` and tracked compiled Python files unless explicitly requested.
- `*.log` runtime logs.
- `converter_config.json`, which contains machine-specific paths.
- `export/` and `exports/` generated output.
- `old/*.zip` archived releases.
- Vendored or generated files.

## Architecture

- Stack: Python 3.13+, PySide6, standard library XML, optional lxml, pygame, and SQLite or SQLCipher.
- Entry point: `main.py`.
- Parser: `parser/bsm_nml_parser.py` parses Traktor NML versions 19 and 20.
- Exporters: `exporter/` writes CDJ/USB, Rekordbox database, Rekordbox XML, and M3U output.
- Background work: `threads/conversion.py` manages conversion operations.
- UI: `ui/` contains dialogs and the ABUZUCOM visual tokens in `ui/brand.py`.
- Utilities: `utils/` contains file, audio, database, playlist, and key handling.
- Tests: `tests/` uses the Python `unittest` runner.
- Version source: `version.py` contains the canonical SemVer application version.

Public surfaces include parser classes and factory functions, exporter entry
points, track and playlist data structures, and the GUI application behavior.
Preserve their existing positional arguments and return shapes.

## Gotchas

- Install from `requirements.lock` for the hashed dependency set.
- `lxml`, `aubio`, and `pysqlcipher3` are optional native features and may need platform build tools.
- The application falls back to standard library XML parsing and SQLite when optional packages are unavailable.
- Dynamic Traktor smart-list expressions are preserved but are not evaluated during export.
- Traktor Pro 4 metadata parsing has a synthetic fixture test. Real collection export still requires validation on target software and hardware.
- `ui/brand.py` is the only source for ABUZUCOM UI colors and fonts. Do not invent palette entries, fonts, logos, or imagery.

## Read before touching

- Parser changes: `parser/bsm_nml_parser.py`, `tests/test_t4_parser.py`.
- Export changes: the relevant exporter and `threads/conversion.py`.
- UI changes: the target dialog and `ui/brand.py`.
- Dependency changes: `requirements.txt`, then regenerate `requirements.lock` only with user authorization.
- Documentation changes: `README.md`, `CHANGELOG.md`, and the relevant file under `developers/`.
