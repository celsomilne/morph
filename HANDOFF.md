# Morph Python 3 handoff

14 December 2026 · [celsomilne/morph](https://github.com/celsomilne/morph) · review branch `cursor/morph-python-heroku24-36c9`

**Start here.** Read AGENTS.md and check upstream activity on [#1462](https://github.com/openaustralia/morph/issues/1462), [#1446](https://github.com/openaustralia/morph/issues/1446), [#1205](https://github.com/openaustralia/morph/issues/1205) and [#1451](https://github.com/openaustralia/morph/issues/1451). This file is a fork-only progress note. Keep it out of upstream submissions. No upstream PR or deployment has been made. Celso will review and submit.

## Ready for human review (narrow first PR)

Branch: [`cursor/morph-python-heroku24-36c9`](https://github.com/celsomilne/morph/tree/cursor/morph-python-heroku24-36c9) · tip `88aec733` · based on upstream `14885f5d`.

One commit, six files, **+81 / −41**. No HANDOFF, no docs commit, no drive-by refactors.

| Path | Change |
| --- | --- |
| `app/lib/morph/runner.rb` | Pass platform into defaults; on heroku-24 skip Python 2 defaults and touch empty `requirements.txt`; do not inject `runtime.txt` when `.python-version` exists |
| `app/lib/morph/docker_runner.rb` | Include `.python-version` among compile-time config files |
| `default_files/python/template/.python-version` | `3.14` → `3.13` (supported by current buildstep) |
| `default_files/python/template/scraper.py` | Python 3 sqlite example; select `title` not missing `h1` |
| `spec/lib/morph/runner_spec.rb` | Config-default regressions for heroku-24 and `.python-version` |
| `spec/lib/morph/docker_runner_spec.rb` | Live heroku-24 template run asserts saved SQLite row |

Docs commit `5f6ddba` stays on `codex/morph-python-3` as a **separate follow-up**.

### Suggested upstream PR description

```markdown
## What and why

On heroku-24, Morph still injected the legacy Python 2 `runtime.txt` /
`requirements.txt` defaults and dropped `.python-version` before compile.
New Python scrapers either failed to build or ran without the intended
interpreter. The example also selected `h1`, which is absent on the live
example.com page, so a successful run could save zero rows.

## What changed

- Pass the scraper's platform into default-file handling.
- On heroku-24, do not inject Python 2 defaults; provide an empty
  `requirements.txt` when missing so the buildpack still detects Python.
- Keep an explicit `.python-version` and include it at compile time.
- Point the Python template at 3.13 and scrape the page `title` into SQLite.

Refs #1446, #1205, #1462.

## How this was checked

- Config-default examples in `spec/lib/morph/runner_spec.rb` (0 failures).
- `make all-tests ARGS="spec/lib/morph/docker_runner_spec.rb --example 'runs the Python template'"` — builds the example on heroku-24 and asserts one SQLite row (`Example Domain`).
- Observed buildstep image `openaustralia/buildstep:heroku-24` digest
  `sha256:00dfefa9d157c4e7f56d239ddec5b19b038f553977910ae8fd64106bf4eed440`
  resolves `3.13` → `3.13.0` (buildpack pin v267 inside herokuish).

## Follow-ups (not in this PR)

1. Documentation update for Python 3 / sqlite3 (fork commit `5f6ddba`, issue #1451).
2. Bump buildstep / herokuish Python buildpack so `3.13` resolves to a current patch (today's Heroku pack has 3.13.18; published image still has 3.13.0). Retest the template after any bump.
3. ScraperWiki Python 3 port on a new branch (#1450) — keep separate from this restore path.
4. morph-cli platform honouring is already in flight as #1533 — do not duplicate.
5. Broader language-example / Docker CI coverage (#1542).

Assisted-by: Codex:gpt-6; Composer (Cursor cloud agent)
```

## Independent re-verification (this session)

Linux amd64 cloud VM, stock Morph compose stack (MySQL 5.7.33, Redis 3.2, Elasticsearch 7.17.7), Ruby 3.0.7 web image.

| Check | Result |
| --- | --- |
| `add_config_defaults_to_directory` Python examples | 10 examples, 0 failures |
| Language templates + `.python-version` copy + live Python Docker template | 14 examples, 0 failures |
| `runs the Python template on heroku-24 and saves its data` | Pass: exit 0, SQLite row `Example Domain` |
| Published buildstep digest | `sha256:00dfefa9d157…` (newer tag move than the earlier handoff digest; same 3.13.0 / 3.12.7 pins) |
| Current Heroku buildpack (main) vs image | main has 3.13.18; image still v267 with 3.13.0 — upgrade is a buildstep change |

Upstream still open and not overlapping this diff: [#1533](https://github.com/openaustralia/morph/pull/1533) (CLI platform), maintainer server-migration work. Do not expand this PR into those.

### Reproduce the focused check

```sh
make up
make dev-scraper-network
make dev-scraper-images
make all-tests ARGS="spec/lib/morph/docker_runner_spec.rb --example 'runs the Python template' --no-profile --format documentation"
```

## Intentionally deferred

- Full 950-example CI re-run in this environment (previous agent already green; not re-run here to keep the turn focused).
- Parser / parliamentary data work paused for this pass under the narrow Morph scope steer.
- No upstream PR, issue comments, merge or deploy.
