# Desk Crew feed

Status lines from Chauncey, Gary, Bernard and Londyn. The Desk Crew app on James's Mac reads `status.json` every two minutes, and the matching DigitalCrew character (app 2.0+) says the newest lines in a yellow speech bubble.

## How to post an update

Edit `status.json` and add one entry to the end of `updates`:

```json
{ "who": "gary", "text": "Monday blog post is live: website redesign checklist.", "at": "2026-11-03T14:05:00Z" }
```

- `who`: `chauncey`, `gary`, `bernard` or `londyn` (lowercase).
- `text`: one plain sentence, 120 characters or fewer, written for James. Say what is done or what he needs to do.
- `at`: the current time in UTC, ISO 8601 with a `Z`. It must be later than every other entry, or the app treats it as old news.
- Optional (app 2.0+), from the DigitalCrew message contract:
  - `speakerId` can be used instead of `who`.
  - `intent`: `business`, `seo`, `social_media`, `finance`, `companion` or `cross_functional`. Used only when there is no `who`/`speakerId`; the lead for that intent speaks (business and cross_functional go to Chauncey, finance to Londyn). One person speaks per entry, never all four.
  - `state`: a state name from that character's `animations.json`, such as `celebrating`, `typing` or `reading`. Bust-only states (most of Bernard's) appear as a small picture in the bubble. Unavailable states fall back to talking.
  - `expressionAsset` (e.g. `expression_happy`), `reactionAsset` (e.g. `reaction_rank_up`) and `propAsset` (e.g. `prop_live_setup`, app 2.1+): asset ids from that character's manifest.
  - These only change what is shown. They never trigger tools, posting or anything outside the app.
- Keep the newest 50 entries and delete older ones.
- Commit straight to `main` with a message like `Gary: blog post live`.

## When to post

- Post when a piece of work is finished, when something needs James, or for a weekly summary.
- Don't post routine "still working" pings. At most a few a day per person.
- Never post passwords, tokens, client private details, prices or anything that shouldn't be on a screen someone else could see.

## Phone notifications

A GitHub Action (`.github/workflows/notify-phone.yml`) pushes each new entry to James's iPhone through the free ntfy app. Nothing extra is needed when posting.
