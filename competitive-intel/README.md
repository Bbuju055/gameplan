# Competitive Intel

**Know the field for a life-sciences client:** the client folder, competitors, the calendar of upcoming
news, and wargames with ready messages. The [getting-started guide](../core/GUIDE.md) covers the whole suite: install, the first day, every command.

**New here? Read [GUIDE.md](GUIDE.md)**: the 10-minute user tutorial: what to type, what
happens at each step, and how to read the output.

## Commands

| Command | What it runs |
|---|---|
| **`/gameplan <client> [space]`** | **The suite's master entry point.** Hands the client to core's set-up-a-client job, whose first two steps are this plugin's: the client folder (client-onboard), then the landscape |
| `/landscape <client> [space]` | The landscape on its own: competitor check (stop 1) → research → timeline → scenarios → the Word landscape → one approval (stop 2), with the folder updates applied on it |
| `/triggers <company or space> [horizon]` | Catalyst timeline only |
| `/wargame <event> [client]` | Scenario planning for one event |

## Install

In Claude Code: `/plugin install competitive-intel --marketplace Bbuju055/gameplan`. It needs `core` beside it.
In the Claude app, the [getting-started guide](../core/GUIDE.md) says how.

## Changelog

- **1.3.0**: a figure only an article gives is written as reported by it; a timeline looks 18 months
  ahead.
- **1.2.0**: a wargame or a timeline run by itself is a Word file and a few lines in chat; the
  landscape's approval gives three lines from page one and a count of what it saves; the field's
  definition decides the first tier and no drug in the client's disease is dropped; an accepted
  claim keeps its mark in the approved file.
- **1.1.0**: /gameplan sets a client up across the suite; /landscape is a Word landscape with two
  stops (the competitor check, one approval); no draft banners, no progress page, no resume hook.
- **1.0.0**: first public release.
