# Design review pages

Somewhere to look at options at the size they will actually be seen, before any
of them go into the app. A screenshot pasted into a chat is judged at whatever
size the chat renders it; an icon judged at 1024 always looks fine.

## The convention

One folder per round, named `YYYY-MM-DD-topic`:

```
design/
  index.html              the list of rounds — add a line when you add a folder
  2026-08-06-icons/
    index.html            the round
    *.png                 its images, copied in rather than linked out
```

Rules that keep this cheap:

- **A round is self-contained.** Its images live beside its page, so deleting
  the folder takes the whole round down and breaks nothing else. Never point a
  page at images owned by another round.
- **Nothing here is linked from the site**, and every page carries
  `<meta name="robots" content="noindex, nofollow">`. These are working pages on
  a public host: unlisted, not secret. Do not put anything here that would
  matter if a stranger read it.
- **Show the thing at the size it is used**, on white and on black. An icon gets
  180, 60 and 40; a screen gets the device width it was captured at.
- **Say what you think.** A page of options with no opinion on it just moves the
  work to whoever opens it. Each option carries a one-line verdict.
- Rounds are never edited after a decision is taken — the next round is a new
  folder. That is what makes the history worth keeping.
