# CLAUDE.md — evernote2obsidian (felciano fork)

This repo is a **fork of [AltoRetrato/evernote2obsidian](https://github.com/AltoRetrato/evernote2obsidian)**. The purpose of work here is to **contribute improvements back upstream**, not to maintain a long-running divergent fork. Every assumption below flows from that.

## Workflow: small, focused, upstream-bound PRs

The user's hard rule: **as soon as a change has standalone added value, it should ship as its own PR.** Do not let unrelated improvements pile up on the same branch.

- **Branch per improvement.** Before starting work that might be upstreamable, create a feature branch off the latest `upstream/main` (e.g. `fix/install-instructions`, `feat/pyproject-toml`). Do not commit speculative or unrelated work to `main`.
- **One concern per PR.** A bug fix, a doc fix, and a packaging change are three PRs, not one. If two unrelated changes end up on the same branch, split them before pushing.
- **Target `upstream`, not `origin`.** PRs should be opened against `AltoRetrato/evernote2obsidian:main`. The `origin` remote (`felciano/evernote2obsidian`) is the working fork.
- **Fetch upstream at the start of every session** and before any branching or PR-status reasoning. Default first move: `git fetch upstream --prune`. This catches merged/closed PRs, new commits, and avoids branching off stale state.
- **Sync before branching.** `git checkout -b <branch> upstream/main` is the default starting move (after the fetch above).
- **`main` strictly mirrors `upstream/main`.** Never commit to `main` and never push anything to `origin/main` beyond what's in upstream. The fork's GitHub view stays clean and `git diff main upstream/main` is always empty.
- **`local-integration` is the always-runnable working branch.** It carries cherry-picks of every in-flight PR fix so `python evernote2obsidian.py` works against a real DB without crashing. **The working tree should normally sit on `local-integration` between tasks** so the user can run the program at any moment without thinking about branches. When opening a new fix PR, branch off `upstream/main` (not `local-integration`); when the fix lands, cherry-pick it onto `local-integration`. Do not push `local-integration` to `origin`.
- **When upstream merges a PR**, refresh `local-integration`: `git fetch upstream && git checkout main && git reset --hard upstream/main && git checkout local-integration && git rebase main && git cherry-pick <still-pending-fix-shas>` (or simpler: reset `local-integration` to `main` and re-cherry-pick whatever's still open).
- PR descriptions should explain the user-facing problem first, link any related upstream issue, and keep the diff minimal.

## Project conventions (do NOT "modernize" without asking)

The audience is **non-technical end users** running a Python script. The flat, dependency-light layout is deliberate. The user's global `~/.claude/CLAUDE.md` defaults (`uv`, Typer, Pydantic Settings, `pyproject.toml`, `src/` layout) **do not apply here** — this is an existing project with established upstream conventions:

- **Package manager: `pip`**, not `uv`. Dependencies live in `requirements.txt`.
- **No `pyproject.toml`** currently. Adding one is plausibly upstream-worthy, but only via an explicit PR discussion — not as a side effect of other work.
- **Flat layout**: scripts live at the repo root (`evernote2obsidian.py`, `evernote2md.py`). No `src/` package directory.
- **CLI/UI**: `prompt_toolkit` TUI, not Typer. Do not introduce Typer.
- **No test suite.** Manual testing against `extra/Evernote_to_Obsidian_Conversion_Test_Note.enex` is the convention. Do not add a `tests/` directory or pytest config without first confirming with the user.
- **Python 3.9+** (tested on 3.11). Avoid 3.10+-only syntax unless the user agrees to bump the floor.
- **Code style**: match surrounding code. The codebase is light on type hints and docstrings — do not impose new standards in unrelated files. If touching a function, leave it at least as readable as you found it; don't reformat the whole file.

When tempted to refactor for "best practices," ask first. Simplicity over packaging conventions is a deliberate choice.

## Repo layout

| Path | Role |
|---|---|
| `evernote2obsidian.py` | Main TUI app: notebook selection, issue scanning, Markdown/HTML export, Obsidian vault checks |
| `evernote2md.py` | Standalone HTML→Markdown converter (Evernote-aware). Imported by `evernote2obsidian.py`; also usable on its own. |
| `requirements.txt` | Runtime dependencies (`beautifulsoup4`, `prompt-toolkit`, `evernote-backup`) |
| `extra/` | Screenshots and the `.enex` test note used as the de-facto conversion fixture |
| `comparison.md` | Feature comparison vs YARLE / Obsidian Importer plugin |
| `README.md` | User-facing install + usage docs (the canonical install instructions for upstream) |

## Running locally

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python evernote2obsidian.py
```

The TUI expects an `evernote-backup` SQLite DB; paths are set via the **Configuration** menu and persisted to `config.json` (gitignored).

## Known gotchas

- The README's "download two files" install path doesn't actually work — `requirements.txt` is needed, and even that may not pull every transitive dependency cleanly (e.g. the `evernote` module imported via pickle deserialization in `list_db`). Fixing the install story is itself a candidate upstream PR.
- Output folders `md/` and `html/` are gitignored, as is `en_backup.db` — never commit user data.
- **The user runs `python evernote2obsidian.py` from the working tree directly**, so any `git checkout` we do in this session changes what they're running. The "always-runnable" branch model above mitigates this: the default state is `local-integration` checked out, with all fixes active. When work requires switching branches (creating a new fix off `upstream/main`, comparing branches, etc.), switch back to `local-integration` when done. Announce both transitions so the user knows when the runtime is in flux.
- **Python loads source files once at process startup** — the program is a long-running TUI that the user keeps re-entering ("Export selected notebooks" → menu → "Export selected notebooks" again). Editing `evernote2obsidian.py` or `evernote2md.py` while that process is alive **does not take effect until they quit and restart Python**. If a fix that's verifiably on disk and verifiably correct in isolation isn't behaving as expected at runtime, the first hypothesis to check is whether the user's Python process predates the fix. Tell them to quit the TUI and start a fresh `python evernote2obsidian.py`.

## Remotes

- `origin` → `felciano/evernote2obsidian` (this fork; push working branches here)
- `upstream` → `AltoRetrato/evernote2obsidian` (parent project; PR target)
