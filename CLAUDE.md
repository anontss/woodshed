# Woodshed: instructions for Claude

A single-page guitar practice tool. The player is early intermediate: barre chords and full songs are fine, theory is new.

## Focus
- Chords and harmony first, improvising next.
- Styles: blues/rock, indie/pop/folk, jazz/neo-soul/funk.
- Sessions are 10 or 25 minutes. Keep starting easy: no setup, no choices needed.
- Show days practised out of the last 14. Never add streaks that reset.
- Weekly goal: 3 days, counting weeks reached. A missed week never lowers the count.

## How to work here
- The owner is new to code and Git. Explain changes in plain language.
- Agree on what to build before building it.
- Keep everything in `index.html`, with no installs, unless agreed otherwise.
- After changing chords or shapes, check that every shape contains only that chord's notes.
- Don't guess the chords of a real song. Mark them unchecked in `songs.md` until confirmed.
- Don't copy lyrics or full tabs into the project.
- Never put passwords, secret keys or personal information in this folder. It is public on GitHub.
  The Supabase publishable key in `index.html` is the one exception: it is designed to be public.

## Where it runs
- Website: https://anontss.github.io/woodshed/ (GitHub Pages, updates when `main` is pushed).
- Data: Supabase project `woodshed`, tables `sessions` and `quiz_answers`. Row Level Security must stay on, so people only reach their own rows.