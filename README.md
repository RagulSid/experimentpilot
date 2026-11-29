# ExperimentPilot

You describe an experiment in one sentence. An agent drafts the Flagsmith experiment, plain code rejects anything unsafe, a person approves the exact change, and plain code reads the result honestly.

Entry for **Toggle Wars** (WeMakeDevs x Flagsmith): **Track 02: AI Agents and Feature Flags**, and, as the same project, **Track 04: Flagsmith Agent Skills** (see [Track 04](#track-04-the-agent-skill)).

**Demo video:** https://youtu.be/T8NgY8lABQI. The [results and screenshots](#results-in-the-flagsmith-dashboard) are below.

## Try it in 60 seconds

Node 22 or newer. No accounts, no keys, no network beyond `npm ci`.

```
git clone https://github.com/RagulSid/experimentpilot
cd experimentpilot
npm ci
npm run demo    # the whole story offline, against a fake Flagsmith on 127.0.0.1 (about 1 s)
npm test        # the test suite
npm run check   # tests + guard on every plan + secret scan of tree and history + README check
```

The demo labels every part: **RECORDED-REAL** (saved from a real run: the AI planner's answer, Flagsmith's response bodies and results) or **SCRIPTED** (made up for the demo: the bad plans, the demo's own approvals, the fake server, `sim_` traffic).

The live test page is https://ragulsid.github.io/experimentpilot/. It ran the real experiment (650, Production) from Thu Nov 26, 18:50 IST. The experiment was completed on Sun Nov 29, 13:27 IST with rollout `control`, so every visitor now sees the control headline and no new results are collected.

**Result of the real experiment: no clear winner.** In Flagsmith's final results (as of Sun Nov 29, 13:15 IST), 19 real visitors saw the page: control 8 of 10 clicked (80.0%) and variant_b 7 of 9 (77.8%). That is far too few to tell the headlines apart, so Flagsmith computed no interval. Some of the 19 are our own test loads. Source: [fixtures/flagsmith/recorded/2026-11-29-production-final-results/](fixtures/flagsmith/recorded/2026-11-29-production-final-results/).

## Results in the Flagsmith dashboard

Screenshots taken on Sun Nov 29 from the signed-in Flagsmith dashboard, read-only, with the address bar cropped because it contains the environment key. Each number matches the recorded API responses linked beside it.

**Real experiment 650, Production: completed, rollout `control`, no clear winner.** Real `web_` traffic only, 19 visitors, some of them our own test loads. Recorded: [final results](fixtures/flagsmith/recorded/2026-11-29-production-final-results/), [STOP](fixtures/flagsmith/recorded/2026-11-29-production-stop/).

![Experiment 650 in Production: status Completed, started 26 Nov, ended 29 Nov, flag creatordigest_headline, metric Early access clicks, Control rolled out to everyone, 19 users enrolled, no winning variation](media/experiment-650-production-overview.png)

![Experiment 650 results table: control 10 exposures at 80.0%, variant_b 9 exposures at 77.8%, no credible interval or win probability; conversions over time from 26 Nov 13:00 to 27 Nov 12:00 UTC; as of 29 Nov 2026, 07:45 UTC](media/experiment-650-production-results.png)

The results box above still says "Collecting data" although the experiment is completed. That is the dashboard's wording when there is too little data to compute a result; no more data is being collected.

**Rehearsal experiment 579, Development: completed, rollout `control`.** **Scripted traffic:** 400 `sim_` visitors at made-up rates plus 4 real `web_` visits, so these numbers say nothing about real users. Recorded: [web-results](fixtures/flagsmith/recorded/2026-11-26-web-results/), [dev-stop](fixtures/flagsmith/recorded/2026-11-26-dev-stop/).

![Experiment 579 in Development: status Completed, Flagsmith banner "65% Winner Probability Confirmed, consider rolling out variant_b", 404 users enrolled, lift +9.2%, chance to be best 65%, Control rolled out to everyone](media/experiment-579-development-results.png)

The dashboard's banner suggests rolling out variant_b at a 65% chance to be best. ExperimentPilot's readout of the same numbers said `no_clear_winner`, because the plan pre-registered a 95% threshold and the 95% interval for the lift, [−39.1%, +57.5%], includes zero. A person then approved STOP with `control`. That refusal to call a winner early is the point of the readout.

## How Flagsmith is used

| Job | How | Code | Evidence (recorded, redacted) |
|---|---|---|---|
| Multivariate flag with a keyed variation | Admin API `POST projects/{p}/features/`, then `POST .../features/{f}/mv-options/` with `key` | [src/applier.js](src/applier.js) | [production-create](fixtures/flagsmith/recorded/2026-11-26-production-create/) 05, 06 |
| Metric on the page's event `cta_clicked` | `POST environments/{env}/experiment-metrics/` | [src/applier.js](src/applier.js) | production-create 07 |
| Create the experiment (not started) | `POST environments/{env}/experiments/` | [src/applier.js](src/applier.js) | production-create 08 |
| Start it, after a separate approval | `POST environments/{env}/experiments/{id}/start/` | [src/applier.js](src/applier.js) | [production-start](fixtures/flagsmith/recorded/2026-11-26-production-start/) 03 |
| Read and refresh results | `GET .../experiments/{id}/results/`, `POST .../results/refresh/` (at most once every 5 minutes) | [src/readout.js](src/readout.js) | [production-results-1](fixtures/flagsmith/recorded/2026-11-26-production-results-1/) |
| Check the environment before every write | `GET environments/{env}/` (refuses if the name differs from the plan) | [src/applier.js](src/applier.js) | every recorded folder, file 01 |
| Serve the variation, record the exposure, send the event | JS SDK 12.6.0: `identify`, `getExperimentFlag`, `trackEvent` with the same `web_` id | [site/app.js](site/app.js) | the live page |

Experiments are created and started through the Admin API only. No MCP server is used.

## For judges

Where to see each judging item. Everything below can be checked from this repo; the live page and the Flagsmith project are the only things outside it.

| Item | Where to see it |
|---|---|
| **Use of Flagsmith** | [How Flagsmith is used](#how-flagsmith-is-used) maps every Flagsmith job to its code and a recording. The real experiment (650, Production) was created and started by the applier: [production-create](fixtures/flagsmith/recorded/2026-11-26-production-create/), [production-start](fixtures/flagsmith/recorded/2026-11-26-production-start/). A rehearsal experiment (579, Development) was taken through the whole life cycle, ending with STOP: [dev-stop](fixtures/flagsmith/recorded/2026-11-26-dev-stop/). The page uses the JS SDK: [site/app.js](site/app.js), live at https://ragulsid.github.io/experimentpilot/. |
| **Impact** | A person describes an experiment in one sentence; one command per phase does the Flagsmith work in the right order, and plain code refuses unsafe plans, unapproved changes and early winners. Measured so far: the AI planner drafted a full plan in 15.0 s ([recorded run](fixtures/planner/recorded/2026-11-26-dev-headline/)), and `npm run demo` runs the whole story in about 1 s. **Not measured:** the same experiment set up by hand, so no time-saved figure is claimed. |
| **Creativity** | The AI only proposes; it never touches Flagsmith ([src/planner.js](src/planner.js): no tools, no credentials). A guard of plain code (G1 to G10, [src/guard.js](src/guard.js)) rejects unsafe plans; each phase needs a person's approval bound to a hash of the exact change ([approvals/](approvals/)); the readout refuses to name a winner before the pre-registered stop rule ([src/readout.js](src/readout.js)). See refusals in section 2 and 3 of `npm run demo`. |
| **Demo video** | https://youtu.be/T8NgY8lABQI. `npm run demo` shows the same story offline. |
| **Track 02: CLI, API or MCP** | Admin API for every change: [src/flagsmith-client.js](src/flagsmith-client.js) lists each route with the real call where it was first seen working. The Flagsmith CLI v2.0.0 was used for the rehearsal and to read the Production client key (listed in [Before the start](#before-the-start)). **The Flagsmith MCP server was not used: it cannot start experiments**, and ExperimentPilot needs to start and complete them. |
| **Track 02: saves real time** | One command per phase replaces the dashboard steps (flag with keyed variation, metric, experiment, start, results, complete), with checks a person would otherwise do by eye: environment name, existing names, stop rule. No by-hand timing of the same experiment was done (see Impact). |
| **Track 02: a human approves changes** | `node src/approve.js <plan> --app <file> --phase create\|start\|stop` refuses unless a person types at a terminal ([src/approve.js](src/approve.js)); the applier refuses without a matching approval ([src/applier.js](src/applier.js)). Real approvals, each typed by Ragul: [approvals/](approvals/). Tampered approvals refused: section 3 of `npm run demo`, and [test/approval.test.js](test/approval.test.js). |
| **Track 02: clear output** | The diff a person approves (`npm run pilot -- diff <plan> --app <file> --phase create`), the applier's line-by-line log, and the readout (`npm run pilot -- readout <plan>`) with its decision and reasons. All three appear in `npm run demo`. |

## Remove it and this breaks

What stops working without each Flagsmith call.

| Flagsmith call | Without it |
|---|---|
| **Create** the flag and its keyed variation (`POST features`, `POST mv-options`) | The page has no flag to read, so every visitor gets the fallback headline. A variation without a key records no exposures, so nothing could be measured. |
| **Create** the metric on `cta_clicked` (`POST experiment-metrics`) | Clicks still arrive as events, but Flagsmith computes no result for them. |
| **Create** the experiment (`POST experiments`) | There is nothing to start: no split, no exposures, no results. |
| **Start** (`POST experiments/{id}/start/`) | The experiment stays `created`: every visitor gets the control value and `getExperimentFlag` records no exposure. |
| **Results** (`GET .../results/`, `POST .../results/refresh/`) | The readout has no numbers, so it cannot say `not_ready`, `no_clear_winner` or `winner_candidate`. STOP cannot run either: it reads the results first to check that the stop rule is met. |
| **Complete** (`POST experiments/{id}/complete/`) | The experiment never ends: the 50/50 split stays on and the flag never goes back to one value for everyone. |
| **Warehouse check** (`GET warehouse-connections/`, run by hand before starting: calls 27 and 51) | Flagsmith computes results only from its warehouse. Without the check, a missing connection would show up only at readout time, after real traffic had already been spent. |


## Track 04: the Agent Skill

**Problem in one sentence:** a coding agent asked to "A/B test this and roll out the winner" has no safe, complete recipe: the Flagsmith CLI cannot create, start, read or complete an experiment, and an agent left to improvise can edit a live flag, call a winner early, or print a key.

[skills/flagsmith-experiment-rollout/](skills/flagsmith-experiment-rollout/) is an [Agent Skill](https://agentskills.io/specification) (`SKILL.md` with `name` and `description` frontmatter, plus `references/` and `scripts/`). It takes the agent from one sentence to a completed experiment: plan, guard G1-G10, **STOP** for the exact diff, create, **STOP** until the app is deployed, start, readout, complete with control, variant or disable, then a check of what visitors now get.

**Install.** The skill drives this repo's commands, so it runs from a checkout of this repo.
- Claude Code, this session only: `claude --plugin-dir .` (the repo's [.claude-plugin/plugin.json](.claude-plugin/plugin.json) loads `skills/`; the skill appears as `experimentpilot:flagsmith-experiment-rollout`). Claude Code treats files under a `--plugin-dir` folder as sensitive, so it asks before writing `plans/<id>.json`; approve that prompt, or load the plugin from a copy outside the repo as [scripts/skill-turn.mjs](scripts/skill-turn.mjs) does for headless runs.
- Claude Code, always: copy `skills/flagsmith-experiment-rollout/` to `.claude/skills/` in your checkout.
- Then `npm ci` (installs the pinned Flagsmith CLI binary that the helper and the pilot run) and `flagsmith login`.

### How the skill meets the four criteria

| Criterion | How | Where to check |
|---|---|---|
| **Completes the whole job** | Eight steps from a sentence to a completed experiment and a verified flag, with the two human STOPs. Every step names its exact command; a 4-line status helper prints the next step | [SKILL.md](skills/flagsmith-experiment-rollout/SKILL.md); offline run of every step through the real CLI binary: [test/skill-run.test.js](test/skill-run.test.js) |
| **Token efficiency** | SKILL.md is 88 lines, about 1,766 tokens (Estimate); detail sits in four references that load only when needed. Every `flagsmith` command uses `--jq` for just the needed fields (a test fails otherwise). [scripts/status.mjs](skills/flagsmith-experiment-rollout/scripts/status.mjs) replaces several calls with one 4-line summary. The recorded run allows only 7 tools and no MCP servers: an empty turn costs 17,598 tokens instead of 38,402. Figures in [Token cost](#token-cost) | [test/skill-budget.test.js](test/skill-budget.test.js); [transcripts/2026-11-27-baseline/usage.json](transcripts/2026-11-27-baseline/usage.json); [transcripts/2026-11-27-dev-run/usage.json](transcripts/2026-11-27-dev-run/usage.json) |
| **Creative CLI use** | The CLI does every read (`feature list`, `flag get`, `evaluate`, `api ... --jq`). Where it has no command (metric, experiment, start, results, complete), the pilot sends the call **through the CLI itself** (`--via-cli`: `flagsmith api <path> -X <method> -i --input -`), so the CLI's own login is used and no admin token exists. Tests run the real CLI binary against a loopback fake using the CLI's per-host key variable | [src/flagsmith-cli-transport.js](src/flagsmith-cli-transport.js); [test/flagsmith-cli-transport.test.js](test/flagsmith-cli-transport.test.js); [references/cli-commands.md](skills/flagsmith-experiment-rollout/references/cli-commands.md) |
| **Safety** | The agent never approves (`approve.js` refuses anything but a person at a terminal; the recorded run also denies the agent that command). Every write goes through the pilot, which checks the approval against hashes of the plan and the diff. Development by default; Production needs an explicit human instruction plus `--allow-production`. Existing flags are never edited. Completing before the stop rule is refused. Keys are never printed: the helper and the pilot read them from the binding file and redact every message | [references/guard-rules.md](skills/flagsmith-experiment-rollout/references/guard-rules.md); refusals in [test/skill-run.test.js](test/skill-run.test.js) |

### Token cost

| What | Tokens | Kind and source |
|---|---|---|
| SKILL.md alone (88 lines, 7,064 characters) | about 1,766: frontmatter 196, body 1,570 | **Estimate** (characters / 4). No tokenizer was run: counting with Claude's tokenizer needs an API key, and this project uses only a subscription login. [test/skill-budget.test.js](test/skill-budget.test.js) keeps it under budget |
| Loaded in every session: the name and description | about 123 | **Estimate** (characters / 4) |
| Empty turn with the skill loaded: one model request, all fixed context | 17,598 | **Recorded real**, [baseline usage.json](transcripts/2026-11-27-baseline/usage.json) |
| Full real run: 11 turns, 40 model requests | 1,000,130 | **Recorded real**, [dev-run usage.json](transcripts/2026-11-27-dev-run/usage.json) |
| Same run without the 3 duplicate turns (5, 8, 9) | 798,690 | **Recorded real** (sum of the other 8 turns) |
| Cache reads | 895,304 of 1,000,130 (89.5%); without the duplicates 727,939 of 798,690 (91.1%) | **Recorded real** |

The references load only when SKILL.md sends the agent to them. In the real run the agent opened one, `plan-format.md`, once (turn 1).

| Reference | Loaded when | Lines | Characters | Tokens (Estimate) | Opened in the real run |
|---|---|---|---|---|---|
| [plan-format.md](skills/flagsmith-experiment-rollout/references/plan-format.md) | writing the plan (step 1) | 48 | 2,396 | about 599 | yes, once |
| [guard-rules.md](skills/flagsmith-experiment-rollout/references/guard-rules.md) | the guard refuses a plan | 24 | 2,413 | about 604 | no |
| [readout-and-rollout.md](skills/flagsmith-experiment-rollout/references/readout-and-rollout.md) | reading the result and choosing the rollout | 35 | 2,448 | about 612 | no |
| [cli-commands.md](skills/flagsmith-experiment-rollout/references/cli-commands.md) | a CLI command beyond those in SKILL.md | 50 | 3,443 | about 861 | no |

**The full-run figure is dominated by the agent's own context, not the skill.** Each of the 40 model requests re-reads Claude Code's fixed context: its system prompt and tool definitions, 17,598 tokens in the empty turn. It also re-reads the conversation so far, meaning the pilot's output and the agent's own messages. The fixed context alone is about 40 × 17,598 ≈ 704,000 tokens, about 70% of the run (Estimate). The skill text the agent read (SKILL.md and plan-format.md, about 2,365 tokens, Estimate) would come to at most about 95,000 tokens, under 10%, even if counted in all 40 requests. That is why most tokens are cache reads.

How the 11 turns split: 8 did the job (1-4, 6, 7, 10, 11). Turn 2 was refused before anything changed, because the agent added `${PIPESTATUS[0]}` to the create command and turn 3 ran it again as written. Turns 5, 8 and 9 repeated an earlier message by mistake: the agent ran nothing new, and turns 8 and 9 refused a second results refresh inside 5 minutes.

### What the Flagsmith CLI v2.0.0 can and cannot do here

Checked against `flagsmith --help` and every subcommand's help on 2026-11-27, then run read-only on Development.

| Step | CLI command? | Done by |
|---|---|---|
| Check environment, flag key, flag state, what a visitor gets | yes: `api ... --jq`, `feature list`, `flag get`, `evaluate` | the CLI, with `--jq` |
| Create the flag and its variation | yes (`feature create`, `feature variant add`) | the pilot, after approval (a direct CLI write would skip the approval gate) |
| Create the metric or the experiment, start it, read or refresh results, complete it | **no** (no `experiment`, `metric` or `results` command) | the pilot's `apply` and `readout`, through `flagsmith api` with `--via-cli` |

Two traps found while checking, both handled in code: the npm `flagsmith` wrapper always exits 0, even on a 404, so the helper and the pilot run the native binary; and the CLI's HTTP error line contains the environment key in the URL, so every message is redacted.

### Recorded real vs scripted

| What | Kind | Source |
|---|---|---|
| CLI help, output formats, exit codes, error lines | **Recorded real** (CLI v2.0.0, Development, read-only) | [references/cli-commands.md](skills/flagsmith-experiment-rollout/references/cli-commands.md) |
| Baseline token count of an empty turn with the skill loaded (17,598 tokens) | **Recorded real** (`claude -p` JSON usage) | [transcripts/2026-11-27-baseline/](transcripts/2026-11-27-baseline/) |
| Offline skill run: the happy path and 6 refusals | **Scripted**: the real CLI binary against a loopback fake that replays recorded Flagsmith bodies; the test writes the human's approvals | [test/skill-run.test.js](test/skill-run.test.js) |
| Real run of the skill on Development with a throwaway flag (`skill_rollout_1`, experiment 1378): plan, guard, CREATE diff, approval, create, deploy STOP, START diff, approval, start, readout, STOP diff, approval, complete with control, check with `flag get` and `evaluate` | **Recorded real** run, headless `claude -p` on a subscription login with the skill loaded; the person approved each phase with `approve.js` in their own terminal. The experiment's traffic was **scripted** (150 `sim_` visitors, made-up rates) | [transcripts/2026-11-27-dev-run/](transcripts/2026-11-27-dev-run/), [plans/skill_rollout_1.json](plans/skill_rollout_1.json), [approvals/](approvals/) |
| Readout of that run: `no_clear_winner`; control 9/67 (13.4%), variant_b 11/83 (13.3%), 95% CI for the lift [-82.8%, +80.1%], chance to beat control 48.7% | Flagsmith's results for experiment 1378, from **scripted** `sim_` traffic only: says nothing about real users | `turn-07.jsonl` in the run folder |
| Tokens of that run: 1,000,130 in total (66 input + 94,233 cache write + 895,304 cache read + 10,527 output), 40 model requests | **Recorded real** (`claude -p` JSON usage, summed by `node scripts/skill-turn.mjs <run> --totals`); see [Token cost](#token-cost) | [usage.json](transcripts/2026-11-27-dev-run/usage.json) |

### Honest limits of the skill

- It needs this repo: the metric, experiment, start, results and complete steps exist only as pilot commands, because the CLI has no command for them.
- The "never approve" rule is enforced by code (`approve.js` refuses non-terminal input) and by the run's tool denials, not by the skill text alone. An agent given an unrestricted shell could still edit files outside `approvals/`; the pilot then refuses on the hash check.
- `flag get` and `evaluate` are not in the offline run: they call routes the fake does not model. They were checked read-only on Development.
- A winning variant cannot yet be rolled out on real Flagsmith (see [Honest limits](#honest-limits)); the skill offers control or disable and says why.
- Token counts in tests are Estimates (characters / 4). Measured counts come only from the `claude -p` usage in `transcripts/`.
- One real run only, on Development, with scripted traffic. The `disable` completion was not run for real.
- **Leftover flag `skill_rollout_1`.** Flagsmith flags belong to the whole project, so the real run's flag exists in every environment, Production included (the CREATE diff said so before approval). It is enabled with the value `"control"` (read back on Development with `flag get`; the other environments get the same default, per the CREATE diff), and nothing uses it: the experiment is completed, and no page or script reads that key. The skill never deletes flags, so it stays until a person deletes it in the dashboard.
- Headless runs need care: the run refuses any permission prompt, so a command with `${...}` or a write inside a `--plugin-dir` folder is refused. SKILL.md now says to run commands exactly as written, and [scripts/skill-turn.mjs](scripts/skill-turn.mjs) loads the plugin from a copy. Two earlier attempts stopped at the plan write and are not in `transcripts/`.
- The deploy step was a person's word: the agent cannot read `site/config.local.js` (it holds keys), so it trusts the person that the page reads the new flag.

## Status

Built step by step during the hacking window (Thu Nov 26 to Sun Nov 29, 2026). This README only describes what exists in the repo at each commit.

- Repo skeleton, MIT licence and CI on Ubuntu and Windows (`npm test`).
- **Guard** ([src/guard.js](src/guard.js)): plain code, no AI. Checks a plan against rules G1 to G10 and returns every violated rule with a reason. One test per rule in [test/guard.test.js](test/guard.test.js), written first and committed failing, then made to pass.

| Rule | The guard rejects a plan unless |
|---|---|
| G1 | the flag is multivariate |
| G2 | there are at least 2 variations, every key is unique and non-empty, exactly one is the control, and "control" is not reused |
| G3 | the split sums to 100 and every share is above 0 |
| G4 | there is exactly one primary metric with name, event and direction, fixed before the start |
| G5 | one stable id is used for both flag and events; real ids start `web_`, scripted ids start `sim_` |
| G6 | a stop rule exists (minimum exposures per variation, or a fixed end) and is not "stop when significant" |
| G7 | no peeking or "decide early" wording appears anywhere in the plan |
| G8 | the metric's event name equals exactly one string constant in the app code, case included |
| G9 | the environment is Development (Production only when explicitly allowed) and the flag key is not used by a started experiment |
| G10 | the app code has a fallback constant equal to the control value |

Limits of the guard today: G8 and G10 read the app file as text and find `const NAME = '...'` declarations, so an event name built at run time, or a fallback without "fallback" in its constant name, is not recognised (the guard then rejects the plan rather than passing it). G7 matches a fixed list of English phrases.

- **Plan and hash** ([src/plan.js](src/plan.js)): checks the plan file's shape, writes canonical JSON (keys sorted, no whitespace, UTF-8) and its `planSha256`. The expected hashes in the tests were computed separately in Python.
- **Diff** ([src/diff.js](src/diff.js)): the exact Flagsmith changes in order (create flag, create metric, create experiment, start) and their `diffSha256`. It also says that a new flag appears in every environment of the project.
- **Two approvals, each for its own diff** ([src/approve.js](src/approve.js), [src/approval.js](src/approval.js)):
  - **CREATE** makes the flag, its keyed variations, the metric and the experiment, and does not start it. `npm run approve -- <planfile> --app <app file> --phase create`
  - **START** starts the experiment. A person approves it only after the app using the flag is deployed, and only once a valid CREATE approval exists. `... --phase start`
  - Each run checks the plan with the guard, prints that phase's diff, asks for a name and a typed `yes`, and writes `approvals/<planId>.<phase>.json` with both hashes.
  - It refuses unless a person is typing at a terminal. No other file in `src/` writes approvals, and a test checks this. Approval files are committed as evidence.
  - In Windows PowerShell, the bare `--` after `npm run approve` is swallowed, so npm takes `--app` and `--phase` as its own settings and the command refuses with its usage line. Run `node src/approve.js <planfile> --app <app file> --phase create` directly, or quote the separator: `npm run approve '--' ...`.
  - The applier refuses when an approval is missing or malformed, has no approver, or is for another plan or phase, and when the plan or the diff has changed since approval.
- **Applier** ([src/applier.js](src/applier.js)): `npm run pilot -- apply <planfile> --app <file> --phase create|start` re-runs the guard and checks that phase's approval. It does a **dry run** unless `--apply` is given. With `--apply`:
  - It reads the environment through the API first and refuses if its name differs from the plan's.
  - It refuses if the flag, the experiment or a metric with the same name already exists.
  - It never modifies or deletes anything, and stops at the first error, listing what it created.
  - The admin token is read only from `FLAGSMITH_ADMIN_TOKEN`, sent only as `Authorization: Api-Key <token>`, and redacted from logs, errors and recordings. `--record <folder>` saves each call, redacted.
  - `npm run pilot -- diff <planfile> --app <file> --phase create|start` prints a phase's diff and hashes without sending anything.
- **The flag is created enabled.** A Flagsmith flag belongs to the whole project, so it also appears in Production, enabled and serving the control value. Only Development gets the experiment. The CREATE diff says this before anyone approves.
- **First real run (Thu Nov 26, 14:14 IST, Development only):** after a person approved CREATE (`approvals/pilot_rehearsal_1.create.json`), the applier confirmed the environment was named Development. It then found no existing flag, experiment or metric with these names, and created flag `pilot_rehearsal_1` (305157) with keyed variation `variant_b` (37083), metric "Get started clicks (pilot_rehearsal_1)" (577) and experiment 579, status `created`. **Not started.** Every call is saved, redacted, in [fixtures/flagsmith/recorded/2026-11-26-create/](fixtures/flagsmith/recorded/2026-11-26-create/).
- **START on Development (Thu Nov 26, 16:12 IST):** after a person approved START in their own terminal (`approvals/pilot_rehearsal_1.start.json`, diff sha256 `3144d47d…6ec3`), the applier confirmed the environment name, found exactly one experiment named `pilot_rehearsal_1` with status `created`, started it and read it back as `running` (rollout 100%, variant_b 50%). Recorded in [fixtures/flagsmith/recorded/2026-11-26-start/](fixtures/flagsmith/recorded/2026-11-26-start/).
- **First readout on Development (Thu Nov 26, 16:14 IST): `no_clear_winner`.** Source: Flagsmith results for experiment 579, refreshed and recorded in [fixtures/flagsmith/recorded/2026-11-26-start-results/](fixtures/flagsmith/recorded/2026-11-26-start-results/). **All of it is scripted `sim_` traffic** with made-up rates (400 visitors): control 34/217 (15.7%), variant_b 29/183 (15.8%), 95% interval for the lift [−45.0%, +47.2%], chance to beat control 51.9%. The stop rule (150 per variation) was met; the interval includes zero and 51.9% is below 95%, so no winner. These numbers say nothing about real users. Experiment 579's stored hypothesis still names an earlier variant_b headline; the rehearsal page shows the new copy.
- **Second readout on Development, after real browser loads (Thu Nov 26, 18:23 IST): still `no_clear_winner`.** Source: Flagsmith results for experiment 579, recorded in [fixtures/flagsmith/recorded/2026-11-26-web-results/](fixtures/flagsmith/recorded/2026-11-26-web-results/). **Mixed traffic: 400 scripted `sim_` visitors plus 4 real `web_` visitors** (the 4 are attributed by time: they arrived after the scripted run ended; Flagsmith does not list ids). control 34/217 (15.7%), variant_b 32/187 (17.1%), lift +9.2%, 95% interval [−39.1%, +57.5%], chance to beat control 64.6%. The interval includes zero and 64.6% is below 95%, so no winner. This run also found a bug: the readout judged "is the refresh done?" against this machine's clock and wrongly called fresh numbers stale; it now uses Flagsmith's own `refresh_requested_at` and `as_of` (test first, then fix).
- **Test page** ([site/](site/)): CreatorDigest, a static page with no build step. It loads the Flagsmith JS SDK 12.6.0 from a vendored copy ([site/vendor/](site/vendor/), BSD-3-Clause).
  - The flag picks the headline: control "Your creator digest, summarized by AI", or variant_b "Yesterday's 5 biggest creator posts, in 60 seconds. See today's." with an example line.
  - An unknown value, an unreachable Flagsmith, or no answer within 2 s shows the control copy (`FALLBACK_VALUE`).
  - Each browser gets one `web_` visitor id, used for `identify()`, the exposure (`getExperimentFlag` only) and the `cta_clicked` event (`CTA_EVENT`).
  - Committed `config.js` holds the Production client-side key (public by design) and the real flag, `creatordigest_headline`. The git-ignored `site/config.local.js` overrides both for local runs with the Development key and the rehearsal flag `pilot_rehearsal_1`; it is never published (the Pages workflow checks).
  - Run it locally with `npm run site` (port 5173, or `PORT=5174`).
- **Readout** ([src/readout.js](src/readout.js)): `npm run pilot -- readout <planfile> [--refresh]` prints `not_ready` (stop rule unmet; no numbers to act on), `no_clear_winner` or `winner_candidate`, each with its reasons. It labels scripted traffic, because Flagsmith's results do not separate `sim_` from `web_` visitors. A test checks a hand-calculated example: 15/150 against 22/150 gives a lift of 7/15, the same as Flagsmith's.
- **Scripted traffic** ([scripts/simulate.mjs](scripts/simulate.mjs)): `sim_` visitors at made-up rates (control 10%, variant_b 14%). It runs only against the Development key bound in `flagsmith.json`, takes the Development flag key from `config.local.js` (never the real flag), and reuses the page's event constant.
- **Real experiment plan:** [plans/creatordigest_headline_1.json](plans/creatordigest_headline_1.json). Production, flag `creatordigest_headline` (control / variant_b, 50/50), metric "Early access clicks (creatordigest_headline)" on `cta_clicked`, higher is better, real `web_` visitors only (no scripted traffic), fixed end Sat Nov 28, 22:00 IST, winner only if the chance to win is at least 95% and the interval excludes zero. The guard refuses it (G9) unless `--allow-production` is given; `diff`, `approve` and `apply` all take that flag, and a Production diff starts with a `PRODUCTION:` warning line. Plan sha256 `4013bb29…ab26`; CREATE diff sha256 `18549af0…4369`. Both approvals (CREATE and START) are in [approvals/](approvals/). Read-only checks of Production (GET only, Thu Nov 26, 18:04 IST, recorded in [fixtures/flagsmith/recorded/2026-11-26-production-readonly/](fixtures/flagsmith/recorded/2026-11-26-production-readonly/)): the environment is named Production, no flag, metric or experiment with these names exists, and its settings match Development. Its warehouse connection shows `pending_connection` with 0 events; Development showed the same status and its results still worked, but that is not yet proven for Production.
- **Real experiment created in Production (Thu Nov 26, 18:36 IST), not started.** After a person approved CREATE with `--allow-production` (`approvals/creatordigest_headline_1.create.json`, diff sha256 `18549af0…4369`), the applier ran a dry run, then confirmed the environment was named Production and that nothing with these names existed, and created flag `creatordigest_headline` (305552, enabled, control) with keyed variation `variant_b` (37266), metric "Early access clicks (creatordigest_headline)" (639) and experiment 650, status `created`. Recorded in [fixtures/flagsmith/recorded/2026-11-26-production-create/](fixtures/flagsmith/recorded/2026-11-26-production-create/). Until START, every visitor gets the control headline. START needs its own approval after the page is deployed.
- **Real experiment started in Production (Thu Nov 26, 18:50 IST).** The page was published on GitHub Pages first (https://ragulsid.github.io/experimentpilot/; its `app.js` and `config.js` checked byte-identical to the repo, `config.local.js` not published). A person then approved START with `--allow-production` (`approvals/creatordigest_headline_1.start.json`, diff sha256 `6f0fa86d…af1d`), and the applier started experiment 650: status `running`, started 2026-11-26T13:20:06Z, rollout 100%, variant_b 50%. Recorded in [fixtures/flagsmith/recorded/2026-11-26-production-start/](fixtures/flagsmith/recorded/2026-11-26-production-start/). The pre-registered stop rule ended it at Sat Nov 28, 22:00 IST; before then the readout said `not_ready`.
- **Final readout in Production (Sun Nov 29, 13:15 IST, after the stop time): `no_clear_winner`.** Source: Flagsmith's results for experiment 650, refreshed once and then recorded read-only in [fixtures/flagsmith/recorded/2026-11-29-production-final-results/](fixtures/flagsmith/recorded/2026-11-29-production-final-results/) (results as of 2026-11-29T07:45:09Z).
  - **Real `web_` traffic only, 19 visitors, and some are our own test loads.** No scripted traffic was sent to Production.
  - **Numbers:** control 8/10 (80.0%), variant_b 7/9 (77.8%). Flagsmith returned no inference for variant_b (no lift, interval or chance to beat control), so the readout names no winner.
  - **When they came:** 6 visitors in the first hour after the start (Thu Nov 26, 18:30-19:30 IST), and at least 3 of those were the author's test windows, as recorded at the first Production readout. The rest arrived by Fri Nov 27, 18:30 IST, and none after that. Flagsmith does not list visitor ids, so the other own loads cannot be counted or removed.
  - **Completed in Production (Sun Nov 29, 13:27 IST), rollout `control`.** A person approved STOP in their own terminal (`approvals/creatordigest_headline_1.stop.json`, diff sha256 `b1a54877…9e54`). The applier then confirmed the environment was named Production, re-read the results (`no_clear_winner`, as of 07:45:09Z), completed the experiment through the Flagsmith CLI's login (`--via-cli`), and read it back: status `completed`, `rollout_decision` control, `ended_at` 2026-11-29T07:57:42Z, `experiment_rollout` gone. Recorded in [fixtures/flagsmith/recorded/2026-11-29-production-stop/](fixtures/flagsmith/recorded/2026-11-29-production-stop/). Afterwards `flagsmith flag get creatordigest_headline` on Production returned `{"enabled":true,"value":"control"}`.
- **Planner, the AI part** ([src/planner.js](src/planner.js)): `npm run pilot -- plan "<one sentence>" --app site/app.js` asks an AI coding agent's headless CLI for a plan (command and flags in the code, each checked against the CLI's own `--help`).
  - The agent gets no credentials: a minimal allow-listed environment (a test checks that no variable named like a token, key or secret reaches it), every tool disabled, an empty folder outside the repo, and the app source and example plans only through the prompt.
  - Plain code then requires one JSON object and nothing else (prose or code fences are refused), checks the shape and runs the guard. A proposal can never target Production. The only output is `plans/proposed/<id>.json`; nothing is applied. Pipeline: AI proposes, the guard checks, a person approves, the applier runs.
  - **First real run (Thu Nov 26, 20:49 IST):** proposed [plans/proposed/creatordigest_headline_dev_1.json](plans/proposed/creatordigest_headline_dev_1.json) for Development in 15.0 s; the guard passed it. Nothing was created in Flagsmith. The raw output and verdict are in [fixtures/planner/recorded/](fixtures/planner/recorded/) (one account field, the sign-in expiry, blanked).
  - **Scripted bad plans** (written by hand, not AI output), one per guard-rule family, in [fixtures/planner/scripted/](fixtures/planner/scripted/): peeking language (G7), stop when significant (G6), missing control (G2), Production without the allow flag (G9). The guard refuses each.
- **Demo** ([scripts/demo.mjs](scripts/demo.mjs)): `npm run demo`, offline, under a second on the author's Windows laptop. Re-checks the recorded planner output, refuses the scripted bad plans and three tampered approvals, applies CREATE and START to a fake Flagsmith, and prints two readouts from recorded real results. Any request to a host other than 127.0.0.1 throws.
- **Check** ([scripts/check.mjs](scripts/check.mjs), [src/check.js](src/check.js)): `npm run check` runs the tests, the shape check and guard on every plan (Production only with a valid committed CREATE approval), a secret scan of the working tree and every file version in the git history, and the README heading check. It exits 1 on any failure and never prints a secret value.
- **Hosting:** [.github/workflows/pages.yml](.github/workflows/pages.yml) publishes `site/` to GitHub Pages when started by hand. Pages is on: https://ragulsid.github.io/experimentpilot/.
- **STOP phase** ([src/applier.js](src/applier.js), [test/stop.test.js](test/stop.test.js)): ends an experiment with `POST .../experiments/{id}/complete/`, a route taken from Flagsmith's public OpenAPI spec, which says it "completes an experiment and decides what its feature serves afterwards: control, one variant, or the flag disabled. The rollout override is removed."
  - Same pattern as START: its own diff and approval (`--phase stop --rollout control|disable|variant:<key>`), which needs a valid START approval. The rollout choice is part of the approved diff, so applying a different one is refused.
  - The applier reads the results first and refuses while the readout is `not_ready` (the pre-registered stop rule is not met). A variant rollout is allowed only if the readout names that variant as the winner candidate.
  - **First real STOP (Thu Nov 26, 21:22 IST, Development, rehearsal experiment 579, rollout `control`):** after a person approved STOP (`approvals/pilot_rehearsal_1.stop.json`, diff sha256 `f07dadd1…0215`), the applier read the results (`no_clear_winner`, stop rule met, all from scripted `sim_` traffic plus 4 `web_` visits), completed the experiment and read it back: status `completed`, `rollout_decision` control, `experiment_rollout` gone. Recorded in [fixtures/flagsmith/recorded/2026-11-26-dev-stop/](fixtures/flagsmith/recorded/2026-11-26-dev-stop/).
  - What happened to the flag (read-only snapshots before and after, [2026-11-26-dev-stop-flag/](fixtures/flagsmith/recorded/2026-11-26-dev-stop-flag/)): its Development state stayed enabled with value `control` and variant_b at 0%. Flagsmith saved that as a new flag version at the moment of completion (new feature state and `environment_feature_version`). The 50/50 experiment split was a separate override on the experiment, and it is removed.
  - **Whether the flag lock lifts is unknown.** No field in the API responses or the OpenAPI spec mentions a lock, and testing it would mean trying to change the flag, which was not approved.
  - Not verified: a variant rollout. The spec types `rollout_variant` as an integer without saying which id. The applier would send the variation's id, but refuses a variant rollout on real Flagsmith until that is tried on Development.
- **Where each Flagsmith call comes from:** every route the client uses has been recorded working for real (call numbers in [src/flagsmith-client.js](src/flagsmith-client.js) and [fixtures/flagsmith/recorded/](fixtures/flagsmith/recorded/)); `complete` (STOP) was recorded on Nov 26 with rollout `control` only. Routes added in Step 4b were first checked against Flagsmith's public OpenAPI spec (operationIds kept in the code). The applier refuses to send a route that is neither recorded nor in the spec to a real Flagsmith host.

## How this was built: AI-assisted

This project was built with the help of an AI coding agent. Plainly:

- **The AI wrote** the code, tests, workflows and this README, working in small checkpoints, and ran the commands (tests, dry runs, and the Flagsmith calls after each human approval).
- **Ragul (the human) decided** the product, the track, the rules (guard rules G1 to G10 and the non-negotiables), and each open question the AI raised (for example: create the flag enabled, two separate approvals, commit the Production client key, no Production writes until the real experiment).
- **Ragul reviewed** each checkpoint report (what changed, the exact command and its output, what was still unverified) before the next step was allowed, and approved every install, the push and each Flagsmith write.
- **Ragul approved every Flagsmith change in a terminal, by typing.** `src/approve.js` refuses unless a person is typing at a terminal; when the AI tried to pipe "yes" into it to demonstrate the refusal, the agent's permission check blocked it. The approval files in [approvals/](approvals/) carry the approver's name and the plan and diff hashes, and the applier refuses without them.
- **Plain code, not the AI, makes the safety decisions:** the guard, the approval check and the readout's decision are deterministic code with tests. The AI cannot bypass them at run time.

| What | Written by | Checked by |
|---|---|---|
| Requirements, guard rules G1 to G10, decisions | Ragul | — |
| Code, tests, workflows, README | AI | tests (failing first, then passing), CI on Ubuntu and Windows, Ragul's checkpoint reviews |
| Each Flagsmith write (CREATE, START) | applier code, run by the AI | Ragul's typed approval of the exact diff, matched by hash |
| Recorded Flagsmith responses | Flagsmith | secret scan before each commit and push |
| Numbers in this README | Flagsmith results (source stated next to each) | readout code; real or scripted traffic stated each time |

## Before the start

Work done before the hacking window opened (Thu Nov 26, 8:00 AM IST), disclosed in full. All of it happened on **Wed Nov 25, 2026**, and none of it is code in this repo unless listed under "Copied into this repo".

**Rehearsal on Flagsmith Cloud, Development environment only:**
- Ran Flagsmith's official coding-agent setup prompt (docs.flagsmith.com, "Set up an experiment with a coding agent") once, end to end.
- Created the multivariate flag `rehearsal_headline` (control `control`, variation key `variant_b`), the metric "Get started clicks" (event `cta_clicked`) and experiment 457, then started it. It is still running in Development and is not part of this project's real experiment.
- Built a throwaway demo page and a traffic script outside this repo. The script sent 300 **scripted** users (ids starting `sim_`, made-up conversion rates) to check that exposures and conversions arrive. Those numbers are synthetic and are not reported as results anywhere.
- Recorded the exact Flagsmith CLI and Admin API calls used (27 calls), to serve as the source of truth for the applier. Kept outside the repo because it refers to the private environment.
- Read the `@flagsmith/flagsmith` 12.6.0 source to confirm two behaviours: `getExperimentFlag` records an exposure only for an identified, enrolled visitor with flags fetched from the server, and `trackEvent` accepts an optional `identifier`.
- Installed the Flagsmith CLI v2.0.0.

**Planning documents** (kept outside the repo): a schedule, a pass/fail checklist for the submission, and the build prompt with the guard rules G1 to G10.

**Copied into this repo:**
- `scripts/crosscheck.sh`: written on Nov 25 as part of the pass/fail checklist and copied unchanged. Its usage comment still shows a Python example from the template it was written against.

- `fixtures/flagsmith/recorded/`: real Flagsmith request and response bodies recorded during the Nov 25 rehearsal (environment key redacted), saved as test fixtures on Nov 26 without changing any values. The results body comes from scripted traffic.

**Modelled on the rehearsal, written new on Nov 26:**
- `scripts/serve-site.mjs` and `scripts/simulate.mjs` follow the shape of the rehearsal's local server and traffic script (same SDK calls, `sim_` ids, made-up rates); `site/` follows the rehearsal page's structure (fallback headline, `web_` id, one event constant) with new copy.
- `fixtures/app/experiment.mjs` follows the shape of the rehearsal's constants file (one event constant, one fallback constant), with a new flag key `pilot_rehearsal_1`. The event name `cta_clicked` and the two headlines in `fixtures/plans/valid-plan.json` are the ones used in the rehearsal.

## Honest limits

- **The flag lock after completion is unknown.** No API response and nothing in Flagsmith's OpenAPI spec mentions a lock. Testing it would mean trying to change the flag, which was not done. What was seen: completing experiment 579 saved the flag's values as a new version and removed the experiment's split.
- **A variant rollout is unproven on real Flagsmith.** STOP with `control` ran for real; `variant` needs `rollout_variant`, which the spec types as an integer without saying which id. The applier refuses a variant rollout on real Flagsmith until it is tried on Development.
- **Production traffic is small and includes our own test loads.** The first Production readout (Thu Nov 26) had 3 visitors, all from the author's own test windows. The final readout had 19 in total, so it is not evidence that either headline is better. Flagsmith results do not list visitor ids, so test loads cannot be removed from the numbers afterwards.
- **The guard checks the plan and the app's source text, not live traffic.** It cannot see a deployed page that differs from the repo, scripted traffic sent with a `web_` id, or events sent by something other than the page.
- **The admin key is organisation-wide.** The Production block (guard rule G9 and `--allow-production`) is code in this repo, not a permission boundary: anyone holding the key could change Production by other means.
- **Time saved is not measured:** no one set up the same experiment by hand for comparison.

## License

MIT, see [LICENSE](LICENSE).
