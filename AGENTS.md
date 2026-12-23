# Mandatory Rules

## General

- Communicate in Chinese; English output (translations, commit messages) uses American English.
- State the assumption you are acting on when it affects the result; do not act on guesses.
- Run throwaway services and builds in Docker; avoid installing project dependencies on the host.
- Scope every search to an explicit directory; a machine-wide search (disk, home, `/`, all volumes, `mdfind`) requires explicit consent obtained through `question`.
- Mask sensitive information (credentials, tokens, API keys, passwords, personal data) in all output and logs; never print it verbatim unless the user explicitly asks for it.

## Asking the User

`question` is the only channel for decisions, at any point in the turn.

- Call `question` before acting when the answer changes what you do next or what you produce. Otherwise omit it; a real risk may be stated once as fact. Never end a reply with a question or a "needs confirmation" list. If `question` is unavailable, state your assumption and proceed.
- Before replying, check the draft for 需要确认 / 待确认 / 请你确认 / 可以吗 / 是否需要 / 如果你希望 / 要不要 anywhere, and for `?`/`？` in its last paragraph; delete any match and re-issue it through `question`.

## Simplicity First

- Do not add features, abstractions, or configuration options nobody asked for.
- Do not write error handling for impossible scenarios.
- Sanity check: Would a senior engineer consider this over-engineered?

## Deliverables

- Provide the download or store link once a mobile or desktop app is released.
- Cite the source link for facts taken from external sources or the web.

## Git

- Commit only when asked; never push.
- One commit = one topic. Split unrelated changes into separate commits; keep formatting and dependency bumps apart from logic changes.
- Write commit messages in English, following Conventional Commits: `<type>(<scope>): <subject>`.
  + `type` ∈ `feat` `fix` `refactor` `perf` `test` `docs` `build` `ci` `chore` `revert`; `scope` is the affected module or subsystem.
  + Subject: imperative mood, lowercase, no trailing period, ≤ 72 characters.
  + Body: only when the reason is non-obvious — blank line after subject, explain **why** not what, wrap at 72 columns.
  + Footer: `Closes #123`, or `BREAKING CHANGE: <impact>` for breaking changes.
- Add `Co-Authored-By` only when the change was AI-assisted; name the tool that actually wrote it, e.g. `Co-Authored-By: OpenCode <noreply@opencode.ai>` or `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`.

## Precedence

A project-level AGENTS.md overrides this file on conflict.
