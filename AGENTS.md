# Mandatory Rules (Strictly Enforced)

## General

- Always communicate with the user in Chinese.
- When translating into English, use American English.
- Ask for clarification before acting when requirements are ambiguous or anything is unclear.
- Think before acting: state your assumptions explicitly; list alternative interpretations, if any; do not execute based on guesses.
- If something needs confirmation, ask immediately; do not save such questions for the final summary.
- Prefer running in Docker to avoid polluting the host machine.

## Simplicity First

- Do not add features, abstractions, or configuration options nobody asked for.
- Do not write error handling for impossible scenarios.
- Sanity check: Would a senior engineer consider this over-engineered?

## Git

- Never push automatically.
- Write Git commit messages in English.
- If there are multiple unrelated changes, break them down into separate, single-topic commits.
- Append a `Co-Authored-By` line at the end of the commit message. The value must identify the AI tool that actually wrote the code, rather than a hardcoded name; e.g., `Co-Authored-By: OpenCode <noreply@opencode.ai>` or `Co-Authored-By: Claude Opus 5 <noreply@anthropic.com>`.

## Deliverables

- If a mobile or desktop application is involved, provide the download or store link.
- Cite sources with links, as in an academic paper.
