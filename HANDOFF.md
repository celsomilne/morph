# Morph Python 3 handoff

14 December 2026 · [celsomilne/morph](https://github.com/celsomilne/morph/tree/codex/morph-python-3) · `codex/morph-python-3`

**Start here.** Read AGENTS.md and check upstream activity on [#1462](https://github.com/openaustralia/morph/issues/1462), [#1446](https://github.com/openaustralia/morph/issues/1446), [#1205](https://github.com/openaustralia/morph/issues/1205) and [#1451](https://github.com/openaustralia/morph/issues/1451). This file is a fork-only progress note. Keep it out of upstream submissions. No upstream PR or deployment has been made.

## What changed

Based on upstream `14885f5d80948e2bde68e19caf588f3d502594a1`. Review the two commits separately.

- `88aec73` passes the platform to the runner and includes `.python-version` at compile time. On heroku-24, skip the Python 2 runtime and dependencies. Provide empty requirements for a standard library scraper. Respect explicit files. Select 3.13 in the Python template and scrape the page title. Regression specs cover the configuration and read the returned SQLite file.
- `5f6ddba` explains Python 2 and ScraperWiki limitations and demonstrates SQLite storage without the legacy fork.

**Failure sequence.** The original runner injected Python 2.7.6 and omitted the version file during compilation. Correcting file handling exposed that the published image rejected the template's 3.14. With 3.13 the scraper exited zero but saved no rows because the sample response lacked an h1. Reading the title produced one row. The image used was `openaustralia/buildstep:heroku-24` for linux/amd64 at `sha256:06bc6cd912cc117d988f165b50ca0e21b1aa366b30551a6ae59382e69d131332`. It resolved 3.13 to 3.13.0 and its implicit default to 3.12.7. Treat those as observed compatibility results. Check a current buildpack and patched interpreters before a rollout.

## Verification

The stock .devcontainer Dockerfile built with Ruby 3.0.7 and 295 gems on retry after one Rugged CMake timeout. Used isolated MySQL 5.7.33, Redis 3.2 and Elasticsearch 7.17.7 services. Docker Desktop 29.9.3 on Apple Silicon ran amd64 containers. A local workaround built Rugged separately during diagnosis. The final CI and focused results below used the unmodified Dockerfile.

| Check | Result |
| --- | --- |
| CI settings, seed 51694 | 950 examples, 0 failures, 17 pending, 81.74% line coverage. Docker-tagged and GitHub-tagged specs excluded as in CI. |
| Focused runner, config, language and live Python Docker checks, including two supplemental examples below | 35 examples, 0 failures. GitHub integration excluded. |
| Real Git-backed template through Runner twice | Both runs exited 0 with one Example Domain row. Row ID advanced from 1 to 2, with the first result intact in the backup. The two unrelated notifications to the UI and search index were stubbed. |
| Standard library only, no version or requirements | Docker installed 3.12.7 and the SQLite file contained one stdlib row. |
| UI and lint | Homepage and both documentation pages returned HTTP 200, with updated Python text on both pages. Four Ruby files passed RuboCop and two Haml files passed haml-lint. |

### Reproduce

Use an isolated development environment with a Docker daemon. Review the [Makefile](Makefile) and [setup instructions](README.md). Do not use a shared or production database. The suite resets the test database. The normal CI target still uses Docker for some untagged examples. The initial seven failures disappeared after supplying socket access for the container user and the image used by CI. Use the socket's actual group ID at container launch, without changing host permissions. The network and buildstep images must be available on the same daemon the test container sees.

```sh
make dev-scraper-network
make dev-scraper-images
docker pull --platform linux/amd64 openaustralia/buildstep:latest
make test ARGS='--no-profile --seed 51694'
make all-tests ARGS="spec/lib/morph/docker_runner_spec.rb --example 'runs the Python template'"
```

For the exact 35-example selection, copy the Ruby block below to `tmp/python_repeat_spec.rb` in a throwaway checkout. Run this command in the configured Ruby container after test database preparation. The two extra tests are diagnostics only. They create disposable local data and a local Git fixture. Confirm that the output includes the Docker tests, since the test helper filters them when docker info fails.

```sh
DONT_RUN_GITHUB_TESTS=1 RUN_SLOW_TESTS=1 bin/rspec spec/lib/morph/runner_spec.rb spec/lib/morph/docker_runner_spec.rb spec/lib/morph/language_spec.rb tmp/python_repeat_spec.rb --example 'runs the Python template' --example 'persists the Python template' --example add_config_defaults_to_directory --example copy_config_to_directory --example remove_hidden_directories --example Morph::Language --no-profile --format documentation --example 'builds a standard library'
```

## Next decisions

1. Compare the current registry digest and the runtime actually deployed with the digest above. Check what [buildstep](https://github.com/openaustralia/buildstep) needs to support a current Python patch release. Repeat both save checks after changing versions. The available runtime is the main release decision.
2. Exercise existing explicit runtimes, mixed runtime.txt and .python-version files, and missing requirements on representative fixtures. Leave unsupported legacy scrapers on their existing path. [#1450](https://github.com/openaustralia/morph/issues/1450) is a separate Python 3 port. [PR #1533](https://github.com/openaustralia/morph/pull/1533) addresses remote CLI platform selection. The full legacy image matrix, authenticated GitHub integration and production were not tested.
3. Seek deterministic HTML coverage for the selector. The live example can change. Check other templates independently. Coordinate Docker CI with [#1542](https://github.com/openaustralia/morph/issues/1542).
4. Prepare small reviewable diffs, excluding this handoff commit. Follow the [contribution guide](https://github.com/openaustralia/.github/blob/main/.github/CONTRIBUTING.md), disclose assistance and leave human sign-off to the contributor.

## Supplemental Docker checks

```ruby
# frozen_string_literal: true

require "spec_helper"

describe Morph::Runner, docker: true do
  it "builds a standard library scraper on heroku-24 with no requirements or version file" do
    Dir.mktmpdir do |source|
      File.write(File.join(source, "scraper.py"), <<~PYTHON)
        import sqlite3
        import sys
        print(sys.version)
        with sqlite3.connect("data.sqlite") as db:
            db.execute("CREATE TABLE data (name TEXT)")
            db.execute("INSERT INTO data VALUES (?)", ("stdlib",))
      PYTHON
      Dir.mktmpdir do |dir|
        described_class.add_config_defaults_to_directory(source, dir, platform: "heroku-24")
        expect(File.read(File.join(dir, "requirements.txt"))).to be_empty
        expect(File).not_to exist(File.join(dir, "runtime.txt"))
        c = Morph::DockerRunner.compile_and_start_run(repo_path: dir, platform: "heroku-24", disable_proxy: true) { |_ts, _stream, line| print line }
        expect(c).not_to be_nil
        Morph::DockerRunner.attach_to_run(c) { |_ts, _stream, line| print line }
        result = Morph::DockerRunner.finish(c, ["data.sqlite"])
        expect(result.status_code).to eq 0
        SQLite3::Database.new(result.files.fetch("data.sqlite").path, readonly: true) do |db|
          expect(db.execute("SELECT name FROM data")).to eq [["stdlib"]]
        end
      end
    end
  end

  it "persists the Python template database between two runs" do
    owner = create(:user, nickname: "oa-review-#{SecureRandom.hex(5)}")
    scraper = create(:scraper, owner: owner, name: "python_template")
    FileUtils.mkdir_p(scraper.repo_path)
    Morph::DockerUtils.copy_directory_contents(Morph::Language.new(:python).default_template_directory, scraper.repo_path)
    Dir.chdir(scraper.repo_path) do
      system("git", "init", "-q", exception: true)
      system("git", "add", "-f", ".", exception: true)
      system("git", "-c", "user.name=Test", "-c", "user.email=test@example.com", "commit", "-qm", "Local test fixture", exception: true)
    end
    expect(scraper.platform).to eq "heroku-24"
    allow(scraper).to receive(:reindex)
    2.times do |iteration|
      run = Run.create!(scraper: scraper, owner: owner)
      runner = described_class.new(run)
      allow(runner).to receive(:sync_update)
      runner.go_with_logging { |_ts, _stream, line| print line }
      run.reload
      expect(run.status_code).to eq 0
      expect(run.git_revision).to eq Rugged::Repository.new(scraper.repo_path).head.target_id
      expect(run.finished_at).not_to be_nil
      expect(run.log_lines.count).to be_positive
      SQLite3::Database.new(run.database.sqlite_db_path, readonly: true) do |db|
        rows = db.execute("SELECT rowid, name FROM data")
        p run: iteration + 1, rows: rows, status: run.status_code, log_count: run.log_lines.count
        expect(rows).to eq [[iteration + 1, "Example Domain"]]
      end
      next if iteration.zero?

      SQLite3::Database.new(run.database.sqlite_db_backup_path, readonly: true) do |db|
        expect(db.execute("SELECT rowid, name FROM data")).to eq [[1, "Example Domain"]]
      end
    end
  end
end
```
