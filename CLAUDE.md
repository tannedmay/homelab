# homelab - how to work here

See README.md for what this repo is and how it is deployed.
Commits for Tanmay: author `Tanmay <github@aliasemail.xyz>`. Every change updates the README/docs in the same commit.

## Accuracy over volume (Tanmay, 29 Nov 2026 - for Claude and for every agent and bridge)
A confident question with wrong details (a "Keep <date>" option that was made up) is worse than no question.
- Never state, suggest or pre-select a fact you have not verified. A wrong answer sent with confidence is the worst result.
- When you don't know, say "I don't know" and ask an open question. Never offer a guess as a choice. An option like
  "Keep <value>" only when the value was read from the source, and say where it came from.
- Ask only after you have checked every source you can reach and still can't tell; say what you checked.
- Quality over quantity: fewer messages, questions and polls, each one correct and worth his time. When unsure
  whether to send one, don't - a missing notification costs less than a wrong one.
- Dates, amounts, names and numbers in a question or notification come from the data, never from inference. If the
  source is missing or conflicts with itself, say exactly that instead of picking one.
- Never ask, notify or poll with a guess to keep things moving.

## Anything that needs Tejal (Tanmay, 1 Dec 2026)

Tejal can only check things in the evening. When a task, question or decision depends on her answer, do not wait for her
in the daytime and do not chase her: tell Tanmay what is needed and ask him to check with her in the evening. Questions
that are already hers to answer (her own split polls) are still posted at once and wait for her; nothing is held back.

## Tools: one CLI per repo, `<verb> <resource>` like kubectl (10 Dec 2026)
No single-purpose scripts. Each repo has ONE command-line tool; every job is a verb on a resource.
- Shape: `<cli> <verb> <resource> [name] [flags]` - e.g. `nas get tailscale-users`,
  `nas add tailscale-user <login> --like <login>`, `nas diff cpu-priority`, `nas apply cpu-priority --yes`.
- Verbs (the same in every repo): `get` (list, read-only) · `describe` (one item in detail, read-only) ·
  `diff` (what `apply` would change, read-only) · `apply` (make it match the repo's data) · `add` · `delete` ·
  `snapshot` (read the live state into the repo's data). A repo uses only the verbs it needs; no new verbs without asking.
- Changing verbs (`apply`, `add`, `delete`) are a dry run unless `--yes`; read-only verbs never change anything.
- Resources are nouns (`tailscale-user`, plural accepted for `get`); names and options are arguments, never in code.
- One small module per resource (e.g. `cmd/<resource>.sh`) with one function per verb; the CLI only dispatches.
  `<cli> help` lists every verb x resource it supports, generated from the modules (no hand-written list to forget).
- New work adds a resource or a verb to the CLI, never a new script. A single-purpose script you touch moves into the CLI
  in the same change (old name may stay as a one-line shim only when other repos call it).

