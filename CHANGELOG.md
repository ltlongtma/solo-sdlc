# Changelog

## 0.3.4

- `commands/gate.md` step 5: push once, after `check-gate` exits 0 locally, with the code and the review files together. CI's `gate` requires each review's `Scope:` at the pushed head (or a docs-only ancestor); pushing code first made the CI gate red until the reviews landed, and the review push re-ran the whole suite on unchanged code. Template `ci.yml` points at the step.

## 0.3.3

- The one-time model question uses the harness's structured-choice prompt (Claude Code: `AskUserQuestion`) with the suggested table, a stronger and a cheaper variant, and free text; it rides along with another question or comes at the end of a finished turn, so it never stops work. An answer to another question does not count as confirming models.

## 0.3.2

- Suggested models are exact IDs of the latest generation (`claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`) in the tier table, the `## Models` template and agent frontmatter; the one-time model question names IDs, not aliases (`haiku` had resolved to Haiku 4.5).
- `integrations.md`: how a full ID reaches a spawn on Claude Code (alias pinned via `ANTHROPIC_DEFAULT_*_MODEL`); the AI offers the `env` block on confirmation and writes it only if the human agrees.

## 0.3.1

- Models are the human's choice: new `## Models` table in `docs/preferences.md` (scaffolded with suggested defaults); every spawn passes the model from it, so nothing inherits the session's model by accident; the AI suggests changes, never edits the table. Until the table carries `Confirmed:`, the AI asks once per session without blocking work (not a B gate). Fix-diff re-review defaults to `standard` unless the fix touches a risk flag.
- `integrations.md`: optional `env` for pinning aliases to full IDs and a `CLAUDE_CODE_SUBAGENT_MODEL` fallback. README: that variable sits below frontmatter (Claude Code ≥ 2.1.251), not above it.
- `evidence`: the PR section references the storyboard and MP4 by relative path and is posted with `gh pr edit --attach`, so the recording plays inline in the PR. Repo-blob `.mp4` links only offered a download.

## 0.3.0

- Artifact-first, harness-agnostic: contract (files + check scripts), instruction (router skill + per-phase references), adapter (agent frontmatter, commands, hooks).
- Machine gate: `check-spec`, `check-plan`, `check-gate` installed by `scaffold.sh`; CI `gate` job (make it a required check); `.githooks/pre-push`. Plan approval and PR sign-off removed.
- B/T/R decision policy: only B items (money-class) stop the AI; others are decided and logged with `reverse with:`.
- Model tiers (`strong` / `standard` / `fast`) with per-task `Tier:` and risk flags; per-harness mapping in `integrations.md`.
- Agents: `qa-breaker` split into `qa-logic` and `qa-ui`; six agents total; reviewer output contract.
- New `evidence` skill: captioned MP4, storyboard PNG, state trace, PR section.
- `sdlc` skill cut to a router; phase detail moved to `references/`; resume via `docs/status.md`; no "one phase = one session".
- Optional SessionStart and Stop hooks driven by `docs/status.md`.
- Upgrading: see README, "Upgrading from 0.2".
