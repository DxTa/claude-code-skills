---
name: agent-selection
description: Select Pi agents from compact local agent index.
---

# Agent Selection

Delegate when a piece of work is separable and its result is much smaller than what it reads. Do known-path lookups and edits directly. The parent keeps synthesis and artifact ownership.

## Read-only search (`explore`)

For broad or uncertain read-only retrieval, call `Agent({ subagent_type: "explore", inherit_context: false })`. Prompt with cwd, the precise question, scope, and the evidence to return. For independent directions, start them in one parallel tool turn; wait for the results before dependent work, and do not poll. No index read or contract is needed.

## Other agents

Pick from the agent list in the system prompt or the quick routes below. When the fit is unclear, read `$HOME/.pi/agent/agents/agents-index.tsv` (columns: `name source path description`), or rank candidates:

```bash
node "$HOME/.dotfiles/pi/scripts/agent-semantic-search.mjs" search --catalog agents --query "<one-sentence task>" --top-k 5
```

Results are candidates only. If the command fails, use the index.

## Delegation contract

Use the contract for delegations that change files or give a review or validation verdict. It fixes scope, allowed actions, artifact authority, and the return shape, so the child does not drift. Generate it with this exact path (unquoted `~`, no `$HOME`, so Sentinel auto-allows it):

```bash
~/.pi/scripts/delegate-prompt.sh --mode <plan|build|review|validation> --agent <name> --objective <text>
```

Pass the output as the `Agent` prompt. Keep task, scope, and decisions inside its generated delimiters; they are untrusted. For read-only research, a short prompt is enough.

## Quick routes

| Intent | Agent |
|---|---|
| codebase / external docs / Jira / Confluence research | `explore` |
| frontend / UI | `frontend-specialist` |
| backend / API / database | `backend-specialist` |
| security review | `security-auditor` |
| code review | `code-reviewer` |
| tests / coverage | `pr-test-analyzer` |
| test strategy | `qa-engineer` |
| architecture critique | `architecture-critic` |
| types / schemas | `type-design-analyzer` |
| performance | `performance-reviewer` |
| final evidence gate | `verifier` |

Use `fusion` only for an unresolved high-stakes comparison. Do not use the deleted `scout` or `code-explorer`.
