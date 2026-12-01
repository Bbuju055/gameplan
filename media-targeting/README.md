# media-targeting

**Pitch the right reporters:** scored lists from a press release, beat lists, and what each campaign
landed. New here? Read [GUIDE.md](GUIDE.md). The [getting-started guide](../core/GUIDE.md) covers the whole suite: install, the first day, every command.

## Commands

| Command | What it does |
|---|---|
| `/target` and a press release | A scored pitch list with the angle to lead with for each reporter, saved as a spreadsheet when you say "use this list" |
| `/media-list <client or topic>` | A beat list from scratch: who covers it now, compared with your list |
| `/outcomes`, a week or two later | Confirm what landed, record it, and get the coverage report |

## Install

In Claude Code: `/plugin install media-targeting --marketplace Bbuju055/gameplan`. It needs `core` beside it.
In the Claude app, the [getting-started guide](../core/GUIDE.md) says how.

## Changelog

- **1.3.0**: a pitch list asks one question for all its thin groups.
- **1.2.0**: a pitch list shows rank, reporter, outlet and angle, with the score and reasons in
  the spreadsheet; a client's media list has a group for reporters who wrote about the client and
  says so when nobody on the beat was found; an angle never links two approved claims; a contact
  that was found is never saved as not found; the coverage report gives a found reporter a line
  only when their pitch produced a placement.
- **1.1.0**: pitch lists build straight away with an angle per reporter and one stop ("use this
  list"); the quiet-period question is asked once when nothing is recorded; files in
  Deliverables/<Client>/; the media list ends core's set-up job without a pitch-list offer;
  journalist-database connectors are used when present.
- **1.0.0**: first public release.
