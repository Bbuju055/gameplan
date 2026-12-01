# Daily Brief

**The daily client media brief and coverage reports,** each approved once before it goes out. The [getting-started guide](../core/GUIDE.md) covers the whole suite: install, the first day, every command.

**New here? Read [GUIDE.md](GUIDE.md)**: the 10-minute user tutorial: what to type, what
happens at each step, and how to read the output.

## Commands

| Command | What it runs |
|---|---|
| **`/brief <client> [date] [--draft-only \| --alert]`** | **The master entry point.** Profile + monitoring load (set up from a sample brief the first time) → gather → curate → one approval → Word deliverable → decisions log. `--draft-only` is the scheduled-morning mode (stops with the draft saved); `--alert` is the off-cycle alert path (checks for wargamed holding language first) |
| `/clips <client or keywords> <period>` | The coverage report: feed + web + an attached monitoring export → verified clips with messages carried, firm-driven or organic, tone → one approval → Word report + clips spreadsheet |

## Install

In Claude Code: `/plugin install daily-brief --marketplace Bbuju055/gameplan`. It needs `core` beside it.
In the Claude app, the [getting-started guide](../core/GUIDE.md) says how.

## Changelog

- **1.3.0**: an "also seen" story stays out of the Word brief unless promoted.
- **1.2.0**: a story in the review is four lines with its link on the headline; briefs are saved
  in the client's own folder.
- **1.1.0**: setup from a sample brief with defaults; one approval under the setup name; the Word
  file in Deliverables/<Client>/Daily briefs/; no unvetted banner; tuning as one list; any
  monitoring connector used in briefs a person starts.
- **1.0.0**: first public release.
