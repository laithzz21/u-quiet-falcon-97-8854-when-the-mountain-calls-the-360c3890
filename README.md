# When the Mountain Calls

[![make.fun](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![rank](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/laithzz21/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/rank.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)
[![reward](https://make.fun/badge/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/laithzz21/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890/reward.svg)](https://make.fun/bounty/u-quiet-falcon-97-8854-when-the-mountain-calls-the-360c3890)

An original desktop browser ASCII roguelike. A seeded mountain pass of nine
connected regions holds one `@` adventurer. Each seed deals one quest —
recover a relic, break a curse, or drive out a beast — and a true clue points
the way. Gear found on the trail (Iron Pitons, Storm Cloak, Ember Lantern)
gates the hazards ahead; ordinary encounters offer real tactical choices
(strike, brace, slip past, retreat), each with a cost. Finish the quest and
the pass itself changes — rockfall and meltwater seal the old trail — for the
return journey home. Death ends the run with the outcome shown.

## Play

Open `game/index.html` in a desktop browser (fully offline, no network).
Arrows/WASD move, bump a foe to fight, `1`–`4` choose a tactic, click a
neighbouring tile or the tactic buttons, `R` starts a new seed.
Add `?seed=97` for a fixed run, or `?shot=cover|encounter|return|end&seed=97`
for the screenshot states.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` there via the vendored make.fun library.

Credits: original ASCII art and code, made for make.fun. MIT licensed.
