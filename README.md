# Berlin Flat Finder: a Claude Code plugin

Let Claude search Berlin's housing sites for you, check the real all-in rent and rules of every listing, keep a tracker, and send polite German/English enquiries, **only after you approve them**.

## What it does

1. Asks for your criteria (people, size, max all-in rent, dates, furnished, Anmeldung, areas).
2. Searches ImmoScout24, Wunderflats, WG-Gesucht, Kleinanzeigen, Immowelt and more **in your own Chrome**.
3. Reads each listing: warm rent, what's extra, min/max stay, "students only", "1 person", WBS, deposit, fees, scam signs.
4. Keeps a Markdown tracker of every flat checked, sent, replied and rejected (with reasons).
5. Sends enquiries you approve and verifies they really arrived.
6. Checks Gmail and site inboxes for replies, quotes them with a translation, and drafts answers.

It never pays, confirms bookings, enters passwords or creates accounts. Those stay with you.

## Install

In Claude Code:

```
/plugin marketplace add imvk01/berlin-flat-finder
/plugin install berlin-flat-finder@berlin-flat-finder
```

## Requirements

- Claude Code with **Claude in Chrome** connected (the extension), and you logged in to the housing sites you want to use.
- Optional: the Gmail connector, to check replies.

## Use

Just ask, for example:

- "Find me a furnished studio in Berlin for 2 people, 25–45 m², max €1,050 all-in, from 1 Jan 2027."
- "Send enquiries to the top 5."
- "Check my housing replies on Gmail."

## Notes

- Sites change their pages. If a step breaks, open an issue or PR to update `references/sites.md`.
- Built for Berlin and Germany. Other German cities work with small changes to the search URLs.
