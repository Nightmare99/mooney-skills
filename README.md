# Mooney skills

This repository contains [mooney-api](mooney-api), an agent skill for importing bank and credit-card statements into Mooney and querying your ledger.

## Install

From the project where you use Codex, run:

```sh
npx --yes skills add https://github.com/Nightmare99/mooney-skills --skill mooney-api --agent codex --copy --yes
```

In Windows PowerShell, substitute `npx.cmd` for `npx`. Add `--global` to install for your user. Replace `codex` to target another supported agent.

## Import a statement

1. In Mooney, create a **Read and write** API key and supply it to your agent as `MOONEY_API_KEY` through its environment or secret store. If you run your own Mooney instance, set `MOONEY_BASE_URL` to its origin.
2. Attach your bank or credit-card statement PDFs and ask the agent to use `$mooney-api` to import them.
3. Open **Transactions** to see the committed items and **Needs review** to resolve uncertain entries.

[Skill instructions](mooney-api/SKILL.md) · [API reference](mooney-api/references/api.md)
