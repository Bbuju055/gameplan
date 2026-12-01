# core

**Start here.** Say *set us up*, then *set up* and a client's name: core sets the client up across
every plugin on one go-ahead, keeps a page of where things stand for each client, and says what's
due whenever you ask. Underneath, it is the base every Gameplan plugin needs: client folders, the
firm's setup, Word and PowerPoint files. New here? Start with the [getting-started guide](GUIDE.md).

## Commands

core's one command is `/today`: what is due across every client, or for one. Every other request
can be made in plain words.

## Install

In Claude Code: `/plugin install core --marketplace Bbuju055/gameplan`, then the same for the plugins you want.
In the Claude app, the [getting-started guide](GUIDE.md) says how.

## Changelog

- **1.3.0**: the "/" list in the Claude app shows commands only; a claim that turns do-not-use loses
  its approval.
- **1.2.0**: the suite's records live in one folder, `Gameplan memory - DO NOT DELETE`, and each
  client has a folder of its own with approved files at the top and drafts in `Drafts`; a folder
  from 1.0.0 or 1.1.0 is moved on one yes; after an approval the reply says the updates were made
  in one line; each plugin shows a plain name and a logo.
- **1.1.0**: setting the agency up asks once; a client is set up in two stops; one approval per output by the person running it, under the name saved at setup;
  the folder approved at onboarding; optional facts never a warning or banner; claims approved
  once and written back; everything people open in `Deliverables/<Client>/` with plain names;
  the set-up-a-client job, the status page, the source rules, and the Word landscape layout.
- **1.0.0**: first public release.
