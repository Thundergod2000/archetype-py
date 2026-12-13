# LLM Integration

This document summarizes the optional, opt-in LLM integration in `archetype-py`.
Everything lives under `archetype/ai/` and is wired into the main CLI through
`archetype/check.py:60` / `archetype/check.py:1038`. The core `archetype check`
pipeline performs no network I/O; only the `archetype ai ...` commands do.

## Design principles

- **Opt-in and off by default.** Importing `archetype.ai` never performs network
  I/O (`archetype/ai/__init__.py:1`). AI is only contacted when an explicit
  `archetype ai` command runs.
- **No vendor SDK, no new runtime dependencies.** The client uses only the
  standard library (`urllib`) and speaks the OpenAI-compatible
  `POST {base_url}/chat/completions` subset (`archetype/ai/client.py:1`).
- **Grounded prompts.** The model receives the project's declared standards, a
  factual import-graph summary produced by Archetype, and the selected source,
  so findings can cite real files/lines (`archetype/ai/prompts.py:1`).
- **Deterministic, validated outputs.** Review responses are parsed into a strict
  schema; AI-drafted rules are compiled and executed through the real rule
  engine before being accepted (`archetype/ai/review.py`,
  `archetype/ai/interview.py`).
- **Secrets never live in the repository.** API keys are read from the
  environment or a user-level config file, never from project files.

## Package layout

| File | Responsibility |
| --- | --- |
| `archetype/ai/__init__.py` | Public exports (`AIConfig`, `load_ai_config`, `run_review`, `ReviewReport`, errors, etc.). |
| `archetype/ai/client.py` | Dependency-free OpenAI-compatible `LLMClient`, JSON extraction, retries. |
| `archetype/ai/config.py` | `AIConfig` dataclass, layered config loading, env parsing, persistence. |
| `archetype/ai/prompts.py` | System/user prompts, 20 hard architecture questions, output schema. |
| `archetype/ai/review.py` | Review context assembly, payload parsing, report formatting, gating. |
| `archetype/ai/interview.py` | Senior questionnaire, deterministic rule generation, AI rule drafting + validation. |
| `archetype/ai/commands.py` | Click commands: `ai setup`, `ai review`, `ai interview`. |
| `archetype/ai/errors.py` | `AIError`, `AIConfigError`, `AIRequestError`, `AIResponseError`. |

## Configuration

`AIConfig` is a frozen dataclass (`archetype/ai/config.py:39`) with safe
defaults: disabled, `openai-compatible` provider, `https://api.openai.com/v1`,
model `gpt-4o-mini`, `ARCHETYPE_AI_API_KEY`, 60s timeout, 1500 output tokens,
temperature `0.0`, 2 retries, `strict = false`, `fail_on = high`, 16,000 snippet
chars, 20 max files.

Loading merges sources so later sources win (`archetype/ai/config.py:295`):

1. Built-in defaults (disabled).
2. User-level config file (`ai.toml`), which may contain the API key.
3. Project-level `[ai]` in `archetype.toml` or `[tool.archetype.ai]` in
   `pyproject.toml` (non-secret settings only).
4. `ARCHETYPE_AI_*` environment variables.
5. Explicit CLI overrides.

The API key is resolved separately: the environment variable named by
`api_key_env` (default `ARCHETYPE_AI_API_KEY`) wins; otherwise the user-level
config `api_key` is used. Project files can never set a key.

- User config path: `%APPDATA%\archetype\ai.toml` on Windows; otherwise
  `$XDG_CONFIG_HOME/archetype/ai.toml` or `~/.config/archetype/ai.toml`
  (`archetype/ai/config.py:66`). Override with `ARCHETYPE_AI_CONFIG`.
- Recognized env vars: `ARCHETYPE_AI_ENABLED`, `PROVIDER`, `BASE_URL`, `MODEL`,
  `API_KEY_ENV`, `TIMEOUT`/`TIMEOUT_SECONDS`, `MAX_OUTPUT_TOKENS`,
  `TEMPERATURE`, `MAX_RETRIES`, `STRICT`, `FAIL_ON`, `MAX_SNIPPET_CHARS`,
  `MAX_FILES` (`archetype/ai/config.py:258`).
- `save_user_ai_config` writes the file and sets `0600` on non-Windows
  (`archetype/ai/config.py:407`). `mask_api_key` keeps keys out of output
  (`archetype/ai/config.py:81`).

## LLM client (`archetype/ai/client.py`)

- `LLMClient.complete(...)` posts `model`, `messages`, `temperature`, and
  `max_tokens`; `complete_json(...)` adds
  `response_format = {"type": "json_object"}` and parses the reply.
- Retries on `{408, 409, 429, 500, 502, 503, 504}` with exponential backoff
  `min(2**attempt, 8.0)`, up to `max_retries` (`archetype/ai/client.py:29`,
  `:190`).
- If a server rejects `response_format` with HTTP 400, it retries once without
  the field, so strict/older OpenAI-compatible servers still work
  (`archetype/ai/client.py:178`).
- `extract_json_object` tolerates fenced code blocks and bare/embedded JSON
  objects (`archetype/ai/client.py:50`).
- Message content may be a string or a list of text parts
  (`archetype/ai/client.py:82`).
- Transport and sleeper are injectable, which enables tests without network
  access (`archetype/ai/client.py:100`).

## AI review (`archetype/ai/review.py`)

**Context assembly** (`build_review_context`, `:279`):

- Target selection: explicit `--file` values, `--changed-from <git-ref>` diff,
  or discovery of Python files. Honors `[tool.archetype]` exclude patterns and
  default excluded dirs, capped at `max_files`.
- `analysis_root` accounts for `src/` layout.
- Standards come from `architecture.py`, `ARCHITECTURE.md`, or
  `docs/ARCHITECTURE.md`.
- `build_graph_facts` renders node/edge counts and up to 200 rendered edges from
  the import graph.
- `build_code_blocks` renders files with line numbers under a total character
  budget and a fair per-file budget, marking truncation.

**Prompt** (`archetype/ai/prompts.py`):

- A principal-architect system prompt requires findings to be grounded in the
  supplied standards, graph facts, and code, and to output JSON only.
- 20 fixed "hard" architecture questions (layering, cycles, boundaries,
  coupling, side effects, auth boundaries, etc.) plus any `--question` extras.
- A strict JSON schema with `summary`, `findings[]` (`severity`, `rule`, `file`,
  `line`, `summary`, `suggestion`, `question`, `confidence`), and `questions[]`.

**Parsing and reporting** (`parse_review_payload`, `:359`):

- Tolerates alternate field names (`issues`, `message`, `description`, `path`,
  `fix`, `standard`).
- Normalizes severities: `critical`/`error` → `high`, `warning`/`warn` →
  `medium`, `note` → `info`; unknown → `medium`.
- Sorts findings by severity, file, then line; merges questions.
- `should_fail(report, fail_on)` gates on the configured threshold
  (`off`/`low`/`medium`/`high`).
- `format_review_text` renders a human-readable report.

## Senior questionnaire and rule authoring (`archetype/ai/interview.py`)

- `QUESTIONS` defines a guided senior questionnaire: cycles, layers,
  dependencies, independence, protected boundaries, public API, deprecation,
  naming, fan-in/fan-out, and free-form `extra_policy`.
- `generate_rules` deterministically maps answers to the public rule DSL
  (`no_cycles`, `layers(...).are_ordered()/are_adjacent()`,
  `imports(...).must_not_import(...)`, `independent(...)`,
  `module(...).only_imported_within(...)`, `public_api(...).enforce()`,
  `deprecated(...)`, `classes_in(...).all_match(...)`,
  `fan_in_at_most`, `fan_out_at_most`).
- `render_architecture` emits a complete `architecture.py`; `render_fragment`
  emits an appendable block with begin/end markers.
- `load_answers` validates known keys and types from a TOML answers file;
  `interactive_answers` runs the questionnaire interactively.
- `validate_generated_source` builds the real import graph and executes the
  generated source through the actual rule engine before anything is written.
- `draft_rule_with_ai` (`--ai-draft`) asks the model for one rule from a
  plain-English policy, strips code fences, checks it parses and contains a rule
  function, then validates it against the live graph. Invalid or erroring rules
  are rejected.

## CLI surface (`archetype/ai/commands.py`)

- `archetype ai setup [path]`
  - `--show`, `--reset`, `--base-url`, `--model`, `--api-key`, `--api-key-env`,
    `--strict/--no-strict`, `--fail-on`, `--non-interactive`, `--verify`.
  - Writes the user-level config only; `--verify` makes a tiny live request.
- `archetype ai review [path]`
  - `--file` (repeatable), `--changed-from`, `--max-files`, `--max-chars`,
    `--question` (repeatable), `--json`, `--strict/--no-strict`, `--fail-on`,
    `--model`, `--no-graph`.
  - Advisory by default. With `--strict` (or `strict = true`), findings at the
    threshold exit `1`. `--json` emits model, reviewed files, truncation info,
    summary, findings, and questions.
- `archetype ai interview [path]`
  - `--answers`, `--template`, `--output`, `--append`, `--force`, `--dry-run`,
    `--ai-draft`, `--validate/--no-validate`, `--model`.
  - Refuses to overwrite silently, writes a fragment when `--append`, and
    validates generated source before writing unless `--dry-run`.

## Security model

- AI is disabled by default and API keys are never read from project files.
- Keys are masked in all output; the user config file is written with restrictive
  permissions where supported.
- The only network I/O is in `archetype/ai/`, and only when an AI command is run
  explicitly; prompts send standards, graph facts, and selected source to the
  configured endpoint.
- `architecture.py` is ordinary executed Python, so `archetype check` and
  `ai interview` carry the same "config-as-code" trust implications documented
  in `SECURITY.md`.

## Tests

The integration is covered by focused suites:

- `tests/test_ai_client.py` — payload/headers, JSON fencing, retries,
  `response_format` fallback, content parts, error handling.
- `tests/test_ai_config.py` — precedence, env parsing, project tables, key
  sources, persistence.
- `tests/test_ai_review.py` — context assembly, payload normalization,
  severity gating, formatting.
- `tests/test_ai_interview.py` — rule generation, rendering, answer validation,
  live-graph validation, AI draft validation.
- `tests/test_ai_cli.py` — command wiring, setup/review/interview behavior,
  strict gating, JSON output.
