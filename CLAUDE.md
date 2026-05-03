# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
bun test                          # Run all tests
bun test test/retry.test.ts       # Run a single test file
bun run typecheck                 # TypeScript type checking
bun run format                    # Format with prettier
bun run format:check              # Check formatting
bun run install-hooks             # Install pre-commit hook (runs format/typecheck/test)
```

Runtime is **Bun**, not Node — `bun test`, not `jest`. `bunfig.toml` is intentionally minimal: `action.yml` pins `--config` to it so Bun resolves runtime config from the action directory rather than the consumer's workspace.

## What This Is

A GitHub Action that lets Claude respond to `@claude` mentions on issues/PRs (**tag mode**) or run tasks via the `prompt` input (**agent mode**). Mode is auto-detected by `detectMode()` in `src/modes/detector.ts`: a `prompt` input triggers agent mode; an entity event with `@claude` (or matching label/assignee) triggers tag mode. `track_progress: true` forces tag mode for entity events.

## How It Runs

Single entrypoint `src/entrypoints/run.ts` orchestrates four phases inline (formerly separate `action.yml` steps):

1. **Prepare** — auth (`setupGitHubToken`), parse context, detect mode, check write permissions, check trigger, dispatch to `prepareTagMode()` or `prepareAgentMode()` (creates tracking comment + branch for tag mode, writes prompt file for agent mode).
2. **Install** — downloads Claude Code CLI from `claude.ai/install.sh` (pinned version in `installClaudeCode()`), with retry. Honors `PATH_TO_CLAUDE_CODE_EXECUTABLE` for custom builds.
3. **Run** — imports `base-action/src/*` directly (not subprocess): `validateEnvironmentVariables`, `setupClaudeCodeSettings`, `installPlugins`, `preparePrompt`, `runClaude`. On PR events, `restoreConfigFromBase()` resets `.claude/` and `.mcp.json` from the base branch first because the PR checkout is attacker-controlled.
4. **Cleanup** (in `finally`) — updates the tracking comment via `updateCommentLink`, writes the step summary via `formatTurnsFromData`.

SSH signing cleanup and GitHub App token revocation are **separate `always()` steps** in `action.yml` — keep them there so they run even if the Bun process crashes.

`base-action/` is also published standalone as `@anthropic-ai/claude-code-base-action` and has its own `CLAUDE.md`. It reads config from `INPUT_`-prefixed env vars set by `action.yml`. Don't break its public API.

## Key Concepts

**Auth priority for GitHub**: `github_token` input (user-provided) > GitHub App OIDC token (default). `claude_code_oauth_token` and `anthropic_api_key` are for the Claude API, not GitHub. See `src/github/token.ts`.

**Provider auth for Claude**: Anthropic API (default), AWS Bedrock (`use_bedrock: true`, OIDC), Google Vertex AI (`use_vertex: true`, OIDC), Microsoft Foundry. Configured in `base-action/src/validate-env.ts`.

**Prompt construction (tag mode)**: `prepareTagMode()` fetches GitHub data (`src/github/data/fetcher.ts`), formats it as markdown (`src/github/data/formatter.ts`), and writes to a temp file via `createPrompt()` (`src/create-prompt/`). The prompt includes issue/PR body, comments, diff, and CI status — this is the most important part of the action.

**Tag-mode tool permissions**: The list in `src/modes/tag/index.ts` intentionally **omits `Edit`/`MultiEdit`/`Write`**. `--permission-mode acceptEdits` auto-allows file edits inside `$GITHUB_WORKSPACE` and denies writes outside (e.g. `~/.bashrc`). Listing those tools explicitly would grant blanket runner-wide write access. Git CLI vs MCP file-ops is selected based on commit-signing config: SSH signing or no signing → `Bash(git ...)`; API commit signing → `mcp__github_file_ops__commit_files`.

**MCP servers** (in `src/mcp/`, auto-installed at runtime): `github-actions-server`, `github-comment-server`, `github-file-ops-server`, `github-inline-comment-server`. Tool names follow `mcp__github_<server>__<tool>`.

## Things That Will Bite You

- **Strict TypeScript**: `noUnusedLocals`, `noUnusedParameters`, and `noUncheckedIndexedAccess` are enabled. Typecheck fails on unused variables and on indexed accesses without narrowing.
- **`GitHubContext` is a discriminated union** (`ParsedGitHubContext` | `AutomationContext`). Call `isEntityContext(context)` before touching `context.entityNumber`/`context.isPR`/`context.payload.issue` etc. Use `isPullRequestEvent`, `isIssueCommentEvent`, etc. for narrower payload access.
- **Token lifecycle**: GitHub App token is obtained early in `run.ts` and revoked in a separate `always()` step in `action.yml`. Don't move revocation into `run.ts` — it won't run if the process crashes. Same for SSH signing cleanup.
- **Error phase attribution**: The catch block in `run.ts` uses `prepareCompleted` to distinguish prepare failures from execution failures. The tracking comment shows different messages for each.
- **`action.yml` outputs reference step IDs**: `execution_file`, `branch_name`, `github_token` reference `steps.run.outputs.*`. If you rename the step ID, update the outputs section too.
- **`inputs` come from env vars, not action inputs directly**: `parseGitHubContext()` in `src/github/context.ts` reads `process.env.PROMPT`, `TRIGGER_PHRASE`, etc. — these are mapped from action inputs by `action.yml`. Add new inputs in both places.
- **PR checkout is attacker-controlled**: `.claude/`, `.mcp.json`, and similar config files are restored from the base branch by `restoreConfigFromBase()` before the CLI reads them. Don't bypass this.
- **Integration tests live in a separate repo (`install-test`)**, not here. The `test/` directory holds unit tests only.

## Code Conventions

- `moduleResolution: "bundler"` — imports don't need `.js` extensions.
- GitHub API calls should use retry logic (`src/utils/retry.ts`).
- Pre-commit hook (installed via `bun run install-hooks`) runs `format:check`, `typecheck`, and `test` — it will autoformat but then fail if you didn't stage the formatted files.
- A `PostToolUse` hook in `.claude/settings.json` runs `bun run format` after every Edit/Write/MultiEdit, so committed code stays formatted.
