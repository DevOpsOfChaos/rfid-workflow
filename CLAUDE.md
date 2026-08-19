# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Windows-first, read-only-by-default GUI/CLI frontend for authorized Proxmark3/Iceman RFID
workflows (currently focused on Hitag S256). It does **not** bundle Proxmark3, flash firmware,
or provide a general RFID copying/attack tool. The project is source-available, not open source
(see `LICENSE`).

Product boundaries that shape every design decision here (see `docs/PRODUCT_SCOPE.md` and
`docs/TECHNICAL_INTEGRITY.md`):

- Live command execution is restricted to a fixed, allowlisted set of read-only PM3 commands.
- No free/interactive PM3 terminal is exposed in normal mode; expert mode exposes registered
  tools with controlled parameters, not raw command input.
- Writes must be read-verify-write-verify, one operation at a time, and only for technologies
  with a concrete adapter that declares the write technically possible.
- Never print keys/passwords/access data in normal status output.

## Commands

Development environment (core, no GUI deps):

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -e .[dev]
.\.venv\Scripts\python -m pytest -q
```

Run a single test file or test:

```powershell
.\.venv\Scripts\python -m pytest tests/test_pm3_discovery_parsers.py -q
.\.venv\Scripts\python -m pytest tests/test_hitag_s256_parser.py::test_name -q
```

GUI dependencies are intentionally kept out of the core dev environment and installed only into
a separate `.venv-gui`:

```powershell
.\scripts\install-windows.ps1 -Dev   # installs [gui,dev] into .venv-gui
.\Start-RFID-GUI.bat                 # runs pm3_workflow_gui.web_desktop.app
```

End-user install/launch (no repo checkout assumptions, bootstraps Python 3.12+ if missing):

```powershell
.\Install-RFID-GUI.bat   # -> scripts\install-windows.ps1
.\Start-RFID-GUI.bat     # -> scripts\run.ps1
```

Diagnostics: `.\scripts\doctor.ps1` checks the local Python/venv/PM3 setup.

CLI (read-only; see `docs/CLI_USAGE.md` for full details):

```powershell
python -m pm3_workflow_gui.cli fixture-summary --fixture-dir tests/fixtures/pm3
python -m pm3_workflow_gui.cli scenario-summary --scenario tests/fixtures/scenarios/<name>.json
python -m pm3_workflow_gui.cli log-summary --log <path.txt>
python -m pm3_workflow_gui.cli latest-log-summary --log-dir "C:\Tools\proxmark3\client\.proxmark3\logs"
python -m pm3_workflow_gui.cli live-scan [--debug]
```

Public source export (private repo -> sanitized staging tree, run from the private working repo):

```powershell
.\scripts\prepare-public-export.ps1 -OutputPath <local-export-prefix> `
  -DenylistPath .\.public-audit-private-patterns.txt -ManifestPath .\public-export-manifest.txt
```

Before publishing/sending the repo, run the security checklist in `SECURITY.md` (`tools/public_repo_audit.py`
plus a `git ls-files` check for key/cert/env patterns) — nothing should print.

No lint/format tooling is currently configured in `pyproject.toml`.

## Architecture

Full detail lives in `docs/ARCHITECTURE.md`; this is the map of how the layers fit together and
where to make changes. Source lives under `src/pm3_workflow_gui/` (there is also a thin shim
package `pm3_workflow_gui/__init__.py` at the repo root that extends `__path__` to `src/`, purely
so `python -m pm3_workflow_gui...` works without an install — real code always goes in `src/`).

**Data flow, source to screen:**

```
PM3 output (live wrapper / session log / fixture / pasted text)
  -> services.capture (Capture Providers)      classify & split into command outputs
  -> pm3.parsers                                extract structured values per command
  -> technologies.registry.detect_technology    turn parsed evidence into a DetectedTechnology
  -> technologies.<adapter>                      turn detection + raw read into a ChipReadResult
  -> services.discovery_facade.DiscoveryFacade   orchestrate the above into UiDiscoverySummary
  -> ui.viewmodel                                shape summary/capabilities for display
  -> web_desktop.bridge -> web_desktop.assets    expose to the pywebview browser UI
```

The CLI (`cli.py`) and the GUI both consume `DiscoveryFacade`; neither should run parser regexes
or build PM3 command strings directly — that logic belongs in `pm3.parsers` / `pm3.commands`.

**Capture Provider layer** (`services/capture.py`): all read-only evidence sources feed the same
facade — `FixtureCaptureProvider` (bundled fixtures/scenarios), `ManualTextCaptureProvider`,
`Pm3LogCaptureProvider` (existing session logs), `LivePm3ReadonlyService` (the real allowlisted
live path). `InteractivePm3Provider` is a documented stub only — do not implement it as a way to
sneak in free-text PM3 input. This layer also classifies session health (`ok`, `command_failed`,
`device_lost`, `unknown`) — `device_lost` must stop any further workflow progress in the caller,
and filters out accidental host-shell commands (`cd`, `dir`, `python ...`, etc.) typed into the
PM3 console, exposing them separately as `ignored_host_commands` rather than treating them as PM3
evidence.

**Session/launch layer** (`pm3/session.py`): models PM3 startup modes (`direct_exe`,
`proxspace_bat`, `client_setup_bash`). The current supported local setup is
`client_setup_bash` against `C:\Tools\proxmark3\client`, with the port omitted for auto-detection
(a forced `-p COMx` is a debug-only override, never the default).

**Parser layer** (`pm3/parsers.py`): must only report a tag as detected/read from *real*
discovery/read command output (`hf search`, `lf search`, `lf hitag hts rdbl ...`), never from
help/capability output (`hf search -h`, `lf hitag hts`, etc.) or from hardware/status output
(`hw version`, `hw tune`). This distinction (help vs. hardware vs. discovery vs. read) is load
bearing throughout the stack — breaking it produces false positive tag detections. Known failure
strings (`UID Request failed!`, `Couldn't identify a chipset`, `Communicating with Proxmark3
device failed`, ...) are recognized explicitly rather than inferred.

**Technology layer** (`technologies/`): `base.py` defines the adapter protocol,
`TechnologyCapabilities`/`CapabilityState` (what actions are available/locked/not-yet-implemented
for a given chip), and read/write result shapes. `registry.py` maps parsed evidence to a
`DetectedTechnology` and then to the concrete adapter (`hitag_s256.py`, `indala.py`,
`generic.py` for MIFARE Classic/EM410x/T5577/unknown). Adding a new technology means adding an
adapter here and wiring detection rules into `detect_technology`, not special-casing it in the UI
or facade.

**Workflow layer** (`workflows/`): `hitag_s256.py` builds structured write plans and verifies
parsed reads against a stored profile — UID is stored but never written, non-UID mismatches are
what matter, and the config page (page 1) is always planned last since it's configuration-
sensitive. `discovery.py` aggregates launch config + parser output into a read-only summary; it
does not automate the interactive shell.

**Profile layer** (`profiles/`): `schema.py` defines JSON-compatible profiles plus write policy
(`write_uid=false`, `write_config_last=true`, default write order `(4, 5, 6, 7, 1)`);
`storage.py`/`backups.py`/`settings.py` handle persistence under the Windows user profile.

**Command/risk layer** (`pm3/commands.py`, `pm3/risk.py`): the canonical list of known PM3
commands and their risk classification (read-only / write / high-risk config / lock-crypto /
attack-brute-force). Any new command surfaced to the UI or live-scan allowlist should be
registered here first.

**UI layer**: `ui/viewmodel.py` is desktop-runtime-free and unit-testable — it turns
`CaptureResult`/`UiDiscoverySummary`/capabilities into display fields and navigation for both
normal and expert mode. `web_desktop/bridge.py` is the only thing allowed to call into services
from the browser side; `web_desktop/assets/` holds the HTML/CSS/JS/locale (`de.json`/`en.json`)
for the pywebview shell; `web_desktop/app.py` is the entry point and fails with a clear message
if `pywebview` isn't installed rather than crashing.

## Testing conventions

- Parsers must be validated against real captured PM3 output (fixtures under
  `tests/fixtures/pm3/`) before being trusted in write-gated workflows — don't trust a parser
  change on synthetic strings alone if a fixture scenario could exercise it.
  `tests/fixtures/scenarios/*.json` compose fixtures into named scenarios (e.g.
  `hitag_s256_blank_before_write.json`).
- `pyproject.toml` sets `pythonpath = ["src"]` and `testpaths = ["tests"]`, so tests import
  `pm3_workflow_gui` directly from source without an editable install being strictly required.
- GUI/pywebview must never become a required dependency of core tests — anything under
  `web_desktop` that needs `pywebview` should be tested through `ui.viewmodel` (which has no
  desktop runtime dependency) rather than through the live desktop app.

## Working in this repo

- Treat the read-only vs. write-gated boundary as a hard constraint, not a style preference:
  when adding a live command, it must go through the fixed allowlist
  (`services/live_pm3_readonly.py`'s `SAFE_LIVE_COMMANDS`/`SAFE_HITAG_READ_COMMANDS`/
  `SAFE_INDALA_READ_COMMANDS`) and be classified in `pm3/risk.py`, not added as ad hoc shell text.
- Files/paths ignored by `.gitignore` (`profiles/private/`, `tests/private_fixtures/`, `private/`,
  `logs/`, dumps, keys/certs, `.venv*`) must stay out of commits; `SECURITY.md` and
  `.public-audit-private-patterns.example.txt` describe the export/audit safeguards around this —
  don't bypass `tools/public_repo_audit.py` when preparing anything for external sharing.
- User-facing strings are localized (`web_desktop/assets/locales/{de,en}.json`); German is the
  primary/default locale for capability-state and status labels (see `CAPABILITY_STATE_LABELS` in
  `technologies/base.py`) — keep new user-facing strings translated in both locale files.
