# Conversation context: Ahoy remembers what just happened

Status: planned (2026-11-17). Next after the screen-aware batch; before agent mode, which reuses
it. This is B4 in the plan.

## The problem

Every command starts from zero. After "draft a mail to Alex about how was your day", saying
"write one to Priya too" opened an unrelated email, because the AI didn't know what "one" or
"too" meant. ChatGPT and Claude feel smart partly because they keep the conversation; Ahoy
doesn't yet.

## What should work

| After | You say | Ahoy understands |
|---|---|---|
| "draft a mail to Alex about how was your day" | "write one to Priya too" | A new draft to Priya with the same message, greeting changed |
| the same | "send the same to Priya" | The same subject and body, new recipient |
| the same | "make it shorter", "more formal", "add that I'll call tonight" | A rewrite of that draft |
| "open Spotify" | "close it" | Quit Spotify |
| "search cheap flights to Goa" | "do that in Safari" | The same search, in Safari |
| "open Chrome" | "now a new tab" | ⌘T in Chrome |
| "volume to 30" | "a bit more" | Already works through the Mac's rules |
| anything | "open Notion" | Unrelated, so a fresh command. Context only matters when the words point back ("it", "that", "same", "another", "too", "again", "instead", "else") |

## How

- **The thread (Mac, in memory):** the last 10 turns within 10 minutes (Clicky also sends its
  last 10 exchanges with each request). Each turn holds what was
  heard, what Ahoy did (the action kinds and their targets: app, query, recipient) and the reply.
  For the last email draft Ahoy made, also its to, subject and body. Cleared after 10 idle
  minutes and when the phone disconnects. Never written to disk, never in History, never
  logged.
- **Sent with each AI request:** an optional `recent` list (heard and did, each capped at about
  200 characters), the last draft (capped at the existing email limits) and the front app's
  name. Never the window title.
- **Interpret prompt, one rule:** recent turns are context for words that point back; a command
  that doesn't point back ignores them. The screen labels rule stays.
- **Email step, revise mode:** when the request points back to the last draft ("make it
  shorter", "same to Priya", "one to Priya too"), it starts from that draft and applies the
  change. Same rules: the person's words win, nothing invented, the greeting check.
- **Replacing a draft (v1):** the revised draft opens as a new compose and Ahoy closes the old
  compose tab. Gmail keeps the old one in Drafts; tidying that up comes with agent mode.
- **Protocol:** additive optional fields on the interpret request (`recent`, `lastDraft`,
  `frontApp`).

## Safety and privacy

- The thread only holds what already went to the AI (the words, and draft text the email step
  wrote), plus the front app's name.
- Blocked apps: when one is in front, its name isn't sent.
- Destructive steps keep their confirm; context never turns a risky step into a safe one.

## Evals

A new **context** set of short conversations (2 or 3 turns, each with the expected result for
the last one), covering every row of the table above, plus "pointing back with no history"
(should be an empty answer, not a guess). Made-up names and addresses only.

## Checks

One row per table line, run from the phone.

## Later (agent mode)

The same thread feeds agent mode's look-act loop, plus the general review card and app memory
(B8).
