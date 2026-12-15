# Diligence

Diligence is an [Agent Skill](https://agentskills.io/specification) for following a task through to a result the user can actually use. It gives the agent a question to ask before starting and before handing work back.

> What could still go wrong when the user tries to use this?

Suppose you ask an agent to fix `--limit 0` so a CSV export contains only the header. The agent changes the argument parser and the command exits successfully. But the exporter treats zero as a missing limit and writes **every record**. Opening the CSV catches the second bug. Checking the help text catches the outdated instructions.

Diligence asks for that extra check when it matters. For a spelling correction, it might take just one comparison with the original sentence.

## Install

Run this in your project and choose your agent when prompted.

```sh
npx skills add bpstr/diligence --skill diligence
```

For Codex across projects, use the global option instead.

```sh
npx skills add bpstr/diligence --skill diligence --agent codex --global
```

To inspect the available skill without installing it, run `npx skills add bpstr/diligence --list`.

## Use it

Mention `$diligence` in Codex to select it explicitly. Other agents have their own invocation syntax. Automatic selection depends on the host. For a standing preference, you can add a line like this to your project's `AGENTS.md` where supported.

> Apply the diligence skill to implementation, research, and editing tasks. Keep routine checks quiet and respect the requested output format.

Try a short prompt.

- `$diligence Fix the typos in this paragraph. Return only the corrected text.`
- `$diligence Can we promise 90 days of export history to every customer? Use the attached release notes and sales deck.`
- `$diligence Fix the CSV export when --limit is zero.`

## What changes

- **Before starting**, the agent identifies the intended outcome, applicable rules, and the assumption most likely to cause trouble.
- **During the work**, it investigates failures, follows the next dependent step, and updates affected documentation and examples within scope.
- **Before delivery**, it checks the actual result against the request and reports material uncertainties. If a likely blocker falls outside its authority, it suggests a concrete next step.

Diligence works alongside domain-specific skills. It adds instructions for how to work. It leaves model reasoning settings and permissions unchanged and requires no runtime scripts or audit report.

Read the [skill instructions](skills/diligence/SKILL.md) or try the [behavior checks](EVALS.md). Licensed under [MIT](LICENSE).
