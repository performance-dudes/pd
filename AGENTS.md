# pd

Claude Code plugin for PDF document signing and verification against the Performance Dudes trust infrastructure.

> **⚠️ Deprecated as a plugin marketplace: add no new skills or plugins here.** They
> belong in the `ai-plugins` marketplaces (`ai-plugins`, `ai-plugins-internal`,
> `ai-plugins-enterprise`). Only the **active signing infrastructure** stays here:
> `scripts/` and the skills `setup-signing` / `sign-document`.

## Installation

Requires the [base workspace repo](https://github.com/performance-dudes/performance-dudes) as parent directory.

```bash
cd performance-dudes          # base workspace
git clone git@github.com:performance-dudes/pd.git
claude plugin marketplace add ./pd
claude plugin install pd@pd
```

## Skills

| Skill | Description |
|-------|-------------|
| `pd:setup-signing` | Generate key pair, create CSR, write signer config |
| `pd:sign-document` | Sign a PDF with PKCS#7 + optional visible stamp + RFC 3161 timestamp |

Moved to `ai-plugins-internal`: `git-worktrees` and `project-structure` (plugin
`workspace`), `bank-vertragsgestaltung` (plugin `sales`).

## Changing a skill

1. Reference docs go in `skills/<name>/references/`
2. Bump `version` in `.claude-plugin/plugin.json` so the cache refreshes
3. Commit, push, `claude plugin install pd@pd`, `/reload-plugins`
