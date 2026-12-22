# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

README.md documents the user-facing behaviour in full: sources, filters, work-authorization sheets, resume rules and every `config.toml` section. This file covers what matters when changing the code.

## Commands

Python 3.11+ (`tomllib`). Always use the project's virtualenv.

```bash
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt

.venv/bin/python run.py                        # fetch every source, write output/jobs.xlsx
.venv/bin/python run.py --config other.toml    # use different settings
.venv/bin/python tailor.py <job link>          # tailor a resume (calls Claude, uses plan quota)
.venv/bin/python tailor.py --dry-run <link>    # fetch the job and write the prompt, no Claude call
.venv/bin/python tailor.py --render-master     # preview the master resume, no Claude call
```

There is no test suite, linter or build step.

**`run.py` has a lasting side effect:** it records every fetched job in `output/jobs.db`, so a test run uses up the "new" flags the user relies on. To try a change, either use a copy of the config with `dir` under `[output]` set to something like `output/dev`, or call one source directly, which stores nothing:

```bash
.venv/bin/python - <<'PY'
import tomllib
from jobscraper.sources import fetch_source
cfg = tomllib.load(open("config.toml", "rb"))
jobs = fetch_source(next(s for s in cfg["sources"] if s["type"] == "applyguy"))
print(len(jobs), jobs[:3])
PY
```

## Architecture

Two independent command-line tools share `config.toml` and the `jobscraper` package.

### `run.py`: the job pipeline

fetch each source → `Store.upsert` → filter → merge duplicates → sort by work authorization → Excel

- Every fetched job is stored unfiltered. Filtering, merging and sorting run on the full history each time, so changes to those rules also apply to old jobs.
- `Job.id` (`"<type>:<source's own id>"`) decides what counts as new. Changing how a source builds ids makes all its jobs look new and leaves the old rows behind.
- The database schema follows the `Job` dataclass. `Store._migrate` adds missing columns to existing databases as nullable `TEXT`; also add the new column to `SCHEMA` in `storage.py`.
- `Job.country` is a comma-separated string (`"CA,US"`, or `"OTHER"` for outside North America). Use the `Job.countries` set for comparisons and `geo.resolve()` to fill it in a source.
- `dedupe.merge` groups jobs that share either a normalized URL or a normalized company and title. Links are transitive, so loosening either key can chain unrelated jobs together. The primary row comes from the earliest source in `config.toml`, matched by the source's `name`; renaming a source orphans the priority of its stored rows until they are fetched again.
- A failing source is reported and skipped, and the run exits with status 1. Let source errors raise instead of returning an empty list.
- Company names are normalized separately in `dedupe.py` (merging) and `workauth.py` (H-1B lookup, with `ALIASES`).

To add a source, follow "Adding a job source" in the README.

### `tailor.py`: resume tailoring

`jd.fetch` → prompt → `claude_cli.ask` → `guard.check` → `render_pdf.fit_one_page` → PDF, DOCX and `changes.md`

- **Truthfulness is the core rule.** The master resume YAML is the only source of facts. `guard.check` must run on Claude's output before anything is rendered, and unsupported rewrites revert to the original wording. The rules in `prompts.py` describe what `guard.py` enforces, so change them together.
- Ids link the steps. `master.py` gives entries and bullets positional ids (`experience.1.b2`), and each tailored bullet must name its `source` id. Employers, titles and dates are always rendered from the master, never from Claude's output.
- Bullets are ordered most relevant first, because `fit_one_page` trims from the end.
- `render.py` (DOCX) and `render_pdf.py` (PDF) implement the same layout separately, sharing only `SECTION_TITLES` and `_chosen`. Make layout changes in both.
- `claude_cli.py` runs `claude -p` with all tools and MCP servers off, and refuses API-key logins so the user is never billed per token. Keep both properties; don't replace it with the Anthropic SDK.
- `jd.py` tries the job platform's public API first, then schema.org `JobPosting` data, then the page text. A result of 200 characters or fewer counts as a failure and moves on to the next method.

## Personal data

`resume/`, `tailored/` and `output/` hold the user's personal data and are git-ignored. Never commit their contents or copy real resume details into tracked files; `master_resume.example.yaml` uses a fictional person.
