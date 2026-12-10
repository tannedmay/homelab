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

## Prompts are never hidden (10 Dec 2026)
A password, passphrase or confirmation prompt (sudo, ssh, gpg, age, git) must reach the terminal the moment it is
printed. A tool that waits for a prompt nobody can see looks hung - the worst kind of failure.
- Never pipe or capture the output of anything that can prompt: no `| grep`, `| tr`, `| sed`, `| awk`, `| head`,
  `$(...)` around it. A prompt has no newline, so every filter holds it back.
- Need the output afterwards? `cmd | tee "$tmpfile"` (tee passes it through unchanged), then read the file.
- Prompts go to the terminal, not to a log or /dev/null; `2>/dev/null` never on a command that can prompt.
- Say before it starts that a prompt is coming ("one sudo prompt"), and every repo's tests check that no filter follows
  a command that prompts.

## Tools: one CLI per system, `<verb> <resource>` like kubectl (10 Dec 2026)
No single-purpose scripts. Each system the code acts on (Tailscale, DSM, the containers, the agent keys, backups,
Paperless, Matrix, ...) has ONE command-line tool, named after the system; every job is a verb on one of its resources.
- Shape: `<system> <verb> <resource> [name] [flags]` - e.g. `tailscale get users`,
  `tailscale add user <login> --like <login>`, `tailscale diff exit-node`, `dsm snapshot reverse-proxy`,
  `containers apply cpu-priority --yes`.
- Verbs (the same in every tool and repo): `get` (list, read-only) · `describe` (one item in detail, read-only) ·
  `diff` (what `apply` would change, read-only) · `apply` (make it match the repo's data) · `add` · `delete` ·
  `snapshot` (read the live state into the repo's data). A tool uses only the verbs it needs; no new verbs without asking.
- Changing verbs (`apply`, `add`, `delete`) are a dry run unless `--yes`; read-only verbs never change anything.
- Resources are nouns of that system (`user`, `exit-node`; plural accepted for `get`); names and options are
  arguments, never in code.
- One small module per resource with one function per verb; the tool only dispatches. `<system>` alone lists its
  resources and verbs, read from the modules (no hand-written list to forget).
- A system's tool lives in the repo that owns that system; other repos call it, never copy it.
- New work adds a resource or a verb to the system's tool (a new system gets a new tool), never a new script. A
  single-purpose script you touch moves into its system's tool in the same change (the old name may stay as a one-line
  shim only when other repos call it).

