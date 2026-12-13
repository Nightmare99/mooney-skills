# Mooney skills

This repository contains [mooney-api](mooney-api), an agent skill for importing bank and credit-card statements into Mooney and querying your ledger.

## Install

Run this from your project and select your agent when prompted.

```sh
npx --yes skills add https://github.com/Nightmare99/mooney-skills --skill mooney-api --copy
```

In Windows PowerShell, substitute `npx.cmd` for `npx`. Add `--global` to install for your user or `--agent <name> --yes` to select a supported agent without prompts. You can also give your agent `SKILL.md` and the reference files in the `mooney-api` folder directly.

## Import a statement

1. In Mooney, create a **Read and write** API key and supply it to your agent as `MOONEY_API_KEY` through its environment or secret store. Set `MOONEY_BASE_URL` to the workspace URL where you created the key. The **Use with an agent** panel shows that URL.
2. Attach your bank or credit-card statement PDFs and ask your agent to use the `mooney-api` skill to import them.
3. Open **Transactions** to see the committed items and **Needs review** to resolve uncertain entries.

[Skill instructions](mooney-api/SKILL.md) · [API reference](mooney-api/references/api.md)
