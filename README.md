# Doppio poster — make.fun entry

[![make.fun](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?ref=qrg7fvky)
[![rank](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/cashbags/makefun-doppio-poster/rank.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?ref=qrg7fvky)
[![reward](https://make.fun/badge/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401/cashbags/makefun-doppio-poster/reward.svg)](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?ref=qrg7fvky)

Entry for the make.fun competition [Make a Doppio poster, post it on X, win $2](https://make.fun/bounty/u-tarekujjaman-make-a-doppio-poster-post-it-on-x-win-2-3ed42401?ref=qrg7fvky).

The poster shows Doppio, the AI note taker for meetings, classes and calls:
it transcribes and summarises in 60+ languages, even mid-sentence. No bot
joins, and audio is never stored. Free: 2 hours a month, no card.

The poster image (`poster.png`, kept with the build notes, not in this repo)
was made in the agent session that built this entry: one bold concept,
timeline-first — the hook is "No bot joins. Audio never stored." with a live
transcript strip showing Bangla switching to English mid-sentence, and the
official Doppio logo unaltered.

The post is the entry: `POST.json` names the X post carrying the poster.
`main.ts` (Node 22) copies `POST.json` to `/output` — that is all it does.
Places go by the post's likes + reposts + quotes at the deadline.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POST.json` is then byte for byte this directory's `POST.json`.
