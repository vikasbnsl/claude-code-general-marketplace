# claude-code-general-marketplace

A public Claude Code plugin marketplace with general-purpose commands and skills.

## What's inside

| Plugin | Components | Description |
|---|---|---|
| `claude-code-general` | `/reprompt`, `/think-critically` | General-purpose toolkit — context-aware prompt refiner and pre-execution critique |

### `/reprompt`

Refines messy, unclear, or contradictory raw input into a well-structured prompt
using the full session context. Session-aware (never re-asks settled questions),
model-aware (Opus / Sonnet / Haiku), and grounded in Karpathy's
context-engineering principles. Asks clarifying questions only when genuine gaps
exist.

```text
/reprompt build a thing that does the search but make it fast and like the
old one but better
```

Claude rewrites this into a clean, paste-ready prompt, asks for confirmation,
then executes.

### `/think-critically`

Pressure-tests a claim, plan, diagnosis, design, or prompt before you commit
to it. Steelman → evidence audit (local repo, ticket tracker, `gh`, or
official docs) → alternatives → failure modes → calibrated recommendation
(`execute now` / `research first` / `run a small experiment` /
`narrow the request` / `reject the premise`).

```text
/think-critically we should migrate this repo to Bun to fix slow CI
```

Claude returns a structured critique and ends with one cheap next step,
without silently executing.

## Install

In Claude Code:

```text
/plugin marketplace add https://github.com/vikasbnsl/claude-code-general-marketplace.git
/plugin install claude-code-general@claude-code-general-marketplace
```

After install, type `/reprompt` in any session.

## Update

Third-party marketplaces don't auto-update. To pull the latest version:

```text
/plugin marketplace update claude-code-general-marketplace
```

If a new component doesn't appear in the slash menu after update, the cache may
be stale. Bumping the marketplace version in this repo and re-running the update
command resolves it.

## Contributing

This is a personal repo, but issues and PRs are welcome. To add a new component:

1. Drop the file under `commands/<name>.md` or `skills/<category>/<name>/SKILL.md`
2. Bump `version` in `.claude-plugin/marketplace.json`
3. Update the table in this README
4. Open a PR

## License

MIT — see [LICENSE](LICENSE).
