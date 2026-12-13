# Plan: opt-in LLM integration for archetype-py (issue #150)

## Rules for the coding agent

- Do **one task per session**. Stop when its "Done when" is met and report what changed.
- Read every file you are about to change. Do not rely on line numbers or APIs from memory or from `LLM_Integration.md`.
- Never run a real LLM request. Tests use a fake transport and no network.
- Do not change the behaviour of `archetype check`, or files under `analysis/`, `dsl/`, `rules/`.
- Do not weaken or delete existing tests. If a task seems to need that, stop and ask.
- After every task: `pytest` and `archetype check .` must pass.
- `archetype/ai/` must never import `archetype.check` (cycle). `check.py` imports `archetype.ai.commands`.

## Verified facts about upstream (main at 6e80eca, v0.7.1)

- Baseline: 539 tests pass, `archetype check .` is 6/6.
- `archetype.run(path, rules=<file>, use_cache=False, config=False)` runs a rules file in an isolated registry against the real graph and returns `Report.results`. It handles the `src/` layout.
- A rule naming a module that does not exist: `passed=False`, `warned=True`, `violation_context` contains `... matched 0 modules. Did you mean: ...`.
- A rule that fails on current code: `passed=False`, `violations` non-empty.
- A rule that raises: `result.error` is set.
- `use_cache=False` writes no cache and does not edit `.gitignore`.
- Top-level public API includes `rule`, `imports`, `module`. `layers`, `no_cycles`, `independent`, `public_api`, `deprecated`, `classes_in`, `functions_in` come from `archetype.rules`.
- `archetype.analysis.git_utils.get_files_changed_from(ref, root, exclude_patterns=...)` already exists.
- `archetype.config.load_check_config(root)` gives `exclude_patterns` and `include_type_checking_imports`.

---

## Task 0: move the work onto current upstream

1. Commit the current work to a branch `ai-wip` and push it to the fork (backup).
2. `git remote add upstream https://github.com/MossabArektout/archetype-py` then `git fetch upstream`.
3. Create `ai-setup-interview` from `upstream/main`.
4. Bring over `archetype/ai/` and `tests/test_ai_*.py`. Re-apply the CLI registration in `check.py` **by hand**. Do not copy the old `check.py`.

**Done when:** old tests still pass on the new base. List any AI tests that fail and why.

# PR 1: setup + interview

## Task 1: optional extra

- `pyproject.toml`: add `ai = ["httpx>=0.27"]` to optional dependencies, and `httpx>=0.27` to `dev`. Core `dependencies` stay unchanged.
- `constraints-minimum.txt`: pin the httpx floor.
- `ai/client.py`: replace the `urllib` transport with `httpx`, imported lazily. Keep the injectable transport. Do not follow redirects.
- Add one helper that raises `click.ClickException` with `pip install "archetype-py[ai]"` when httpx is missing. Call it at the start of every `ai` command.
- `archetype --help` and `archetype check` must work without httpx.

**Tests:** set `sys.modules["httpx"] = None`; each `ai` command exits non-zero with the install message; `check` still works.

## Task 2: configuration (security)

- No default `base_url`, `model` or provider. Remove `gpt-4o-mini`, the OpenAI URL and the `provider` field. If unset, say to run `archetype ai setup`.
- API key comes **only** from the environment variable named by `api_key_env`. Remove `api_key` from the user config file and remove `--api-key`.
- Project files (`archetype.toml`, `pyproject.toml`) may set **only** `strict`, `fail_on`, `max_files`, `max_snippet_chars`. They must not set `enabled`, `base_url`, `model`, `api_key_env`. Warn and ignore.
- Refuse to send a key over `http://` unless the host is localhost.
- `ai setup` writes non-secret settings to the user config and prints the `export` / PowerShell line for the key.

**Tests:** a hostile `archetype.toml` setting `base_url` and `api_key_env = "AWS_SECRET_ACCESS_KEY"` has no effect; missing model or URL gives a clear error; the config file never contains a key.

## Task 3: safe check for generated code

New `ai/safety.py`: validate source with `ast` **before it is ever executed**. Required for AI drafts.

- Top level: docstring, `from __future__ import annotations`, `from archetype import ...`, `from archetype.rules import ...` (no aliases, names from the public list above), and functions.
- Each function: no arguments, exactly one decorator `@rule("<string literal>")`.
- Body: docstring and expression calls only. Each call chain starts at an allowed DSL name; no attribute starting with `_`; arguments are literals or lists of literals.
- Everything else is rejected.

**Tests:** reject `import os`, `__import__(...)`, `open(...)`, dunder access, extra decorators, default arguments, f-strings, top-level calls. Accept every output of `generate_rules`.

## Task 4: validate against the real graph

In `ai/interview.py`, replace custom graph/engine execution with `archetype.run()`:

- Write the candidate to a temporary directory outside the project.
- Call `run(path, rules=tmp, use_cache=False, config=False, exclude=..., include_type_checking=...)`, taking the last two from `load_check_config`.
- Classify each rule: `OK`, `MISSING` (violation_context says "matched 0 modules"), `FAILS` (violations), `ERROR` (result.error).
- Catch load failures (syntax error, duplicate rule name) and show a clean message.

Behaviour:

| Status | Deterministic rules | AI draft |
|---|---|---|
| OK | write | write |
| MISSING | flag, confirm before writing | reject |
| FAILS | flag, confirm before writing | flag, confirm before writing |
| ERROR | refuse | reject |

- Non-interactive runs need `--allow-flagged` to write flagged rules.
- `--dry-run` also validates. Remove `--no-validate`.
- `--append`: validate the **merged** file, not the fragment alone.
- Never overwrite an existing `architecture.py` without `--force`.

**Tests:** one per table row, plus `src/` layout, plus duplicate rule name on append.

## Task 5: self-rules, docs, PR

- `architecture.py`: add a rule that `analysis`, `dsl`, `rules`, `plugin`, `api` must not import `archetype.ai`.
- `docs/` (CLI page), `CHANGELOG.md`. If `README.md` changes, run `python scripts/generate_pypi_md.py`.
- PR 1 must contain **no review code**: no `review.py`, no review prompts, no review exports in `ai/__init__.py`. Keep them on `ai-wip`.
- PR description: what and why, `Refs #150`, and state that AI assistance was used (required by CONTRIBUTING.md).

**Done when:** `pytest`, `archetype check .`, and `pip install -e ".[dev]" -c constraints-minimum.txt && pytest` pass. CI also runs Windows and Python 3.11 to 3.14, so avoid POSIX-only paths and permissions in tests.

# PR 2: review (start after PR 1 merges)

## Task 6: context

- Branch from updated `upstream/main`; bring review code from `ai-wip`.
- Reuse `get_files_changed_from`. Reject refs starting with `-`; show a clean error on git failure.
- Explicit `--file` paths must resolve inside the project.
- Get rule names and current violations from `archetype.run(path, use_cache=False)`. No `architecture.py` means: stop and suggest `archetype ai interview`.
- Record, per file, the last line actually sent to the model.
- Before sending, print the endpoint host and file count.

## Task 7: strict finding filter

Keep a finding only if **all** hold:

1. `file` is one of the files sent (normalized relative POSIX path).
2. `line` is an integer from 1 to the last line sent for that file.
3. `rule` exactly equals a registered rule name.

Drop the rest and report the count and reasons. Put the valid rule names in the prompt. The 20 questions are thinking aids only. Remove the model's free-form `questions[]`, and label `summary` as unverified.

**Tests:** fabricated file, line 0, line past truncation, unknown rule, path traversal, all findings dropped.

## Task 8: gating and docs

- Exit 0 by default. Exit 1 only when strict is on and a **surviving** finding meets `fail_on`.
- `--fail-on` alone only sets the threshold.
- `archetype check` output and exit codes are unchanged.
- Docs, changelog, PR description.

---

## Decisions to confirm (change before running)

1. `httpx` as the extra's dependency. The alternative is the `openai` SDK.
2. Keys from environment variables only (stored keys removed).
3. A finding's `rule` must be a name from `architecture.py`; prose standards in `ARCHITECTURE.md` cannot be cited.
4. `--ai-draft` ships in PR 1.
