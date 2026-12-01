# narrative-pulse

**Narrative Pulse.** When an investor, a partner's BD team, or a journalist asks an AI engine about
a client or its drug class: what comes back, is it accurate, who gets cited, and did our work
move it? This plugin measures that, scored against the client folder's approved claims, before each
catalyst and about monthly otherwise. New here? Read [GUIDE.md](GUIDE.md). The [getting-started guide](../core/GUIDE.md) covers the whole suite: install, the first day, every command.

## Commands

| Command | What it does | Stops for the user |
|---|---|---|
| `/pulse <client>`, first time | Builds the question set from the client folder, the latest landscape run and the client's own questions, writes `narrative/`, then runs the baseline (two passes per engine) | Once: approving the findings, which also approves the report |
| `/pulse <client> --baseline` | First measurement: two passes per engine, becomes the baseline | Once: approving the findings |
| `/pulse <client>` | Standing run, read against the last approved run: what is new, what is still there, what was not found this time | Once: approving the findings |
| "add a question …", "drop the one about …" | Changes the question set from the next run | No |

## Install

In Claude Code: `/plugin install narrative-pulse --marketplace Bbuju055/gameplan`. It needs `core` beside it.
In the Claude app, the [getting-started guide](../core/GUIDE.md) says how.

## Changelog

- **1.3.0**: a later run shows what changed since the last approved one.
- **1.2.0**: the review saves its page first and shows only what needs a decision; a first
  measurement cut short is scored on what was recorded and says it is partial.
- **1.1.0**: no setup question and no question confirmation; one approval that also approves the
  report; the report is named for the engines measured and saved in Deliverables/<Client>/.
- **1.0.0**: first public release. Planned: a diff against the baseline, catalyst-driven
  scheduling, `/pulse-tune`.
