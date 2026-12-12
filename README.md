# POLAROID PANIC — Develop or Rug

**The darkroom where poidh claims get judged: rub the polaroid, spot the fake, swipe the verdict.**

Built for [poidh bounty #1584 — "Make the best poidh mobile game"](https://poidh.xyz/base/bounty/1584).

You're the darkroom judge for poidh claims. Polaroids slide in under the red safelight — hold and
rub with your thumb to develop them, and fake proof betrays itself as it appears: six fingers,
three eyes, warped signs, impossible dates, shadows pointing the wrong way. Swipe right **REAL**,
left **RUG**, before the timer dies. Judge half-developed for combo, or rub fully for certainty.

## By the numbers

- **10-card daily stack** — exactly 5 real / 5 fake, same seeded stack for everyone (UTC date seed)
- **Endless mode** — 60-second clock, +2s per correct verdict, 3 strikes
- **14 procedural defect types** — extra finger, three eyes, warped sign text, mirrored sign text,
  PO1DH misspelling, February 30th, wrong-way shadow, two suns, floating prop, mismatched puddle
  reflection, extra limb, melted fence, cloned birds, noon-stamp/night-sky clock mismatch
- **10 procedural scenes** — dino at the drain, cat courier, duck on pond patrol, cyclist, birthday
  cake, beach cleanup, robot gardener, surfer, baker, kite over rooftops
- **5-member panel** — Shade (shadows), Letters (text), Calendar (dates), Anatomy (bodies),
  Physics (gravity) — one quorum meter (0–100%) to convince, one reason line per verdict,
  every fake explained with the defect circled
- **Scoring** — correct +100, speed bonus up to +50, efficiency bonus +25 for judging at ≤80%
  developed, streak multiplier up to ×5, wrong −75, timeout −50; grades S/A/B/C/D
- **Timers** — 8s → 7s → 6s across the daily stack; a full run takes ~75–90 seconds
- **Shareable grade card** — 1080×1350 PNG generated in-browser, spoiler-free verdict grid
- **Single file, <150KB, zero network requests** — works offline after load; all art and sound
  are procedural in code (canvas 2D + WebAudio), no third-party assets, fonts, or logos

## How to play

1. **Hold and rub** anywhere on the polaroid — the whole photo develops (chemical bloom + rub
   streaks). Defects glint at 35% / 55% / 75% developed and stay visible.
2. Read the **PROVE:** strip — that's the bounty requirement the photo claims to satisfy.
3. **Swipe right = REAL, left = RUG** — or tap the big buttons, or use ←/→ keys. Space develops.
4. Watch the panel: each member guards one domain and tells you why you were wrong.

Accessibility: one-thumb play, 320px+ viewports, safe-area insets, reduced-motion support,
mute + haptics toggles (persisted), colourblind-safe stamps (text + shape + colour),
aria-live verdict announcements, no camera permission, no account, no wallet, no ads.

## Bounty brief checklist

- ✅ Playable in a phone browser, deployed as a static page — `index.html`
- ✅ Mobile-friendly, intuitive touch: rub + swipe, buttons and keyboard too
- ✅ poidh in theme, visuals and mechanics: judging photographic proof claims, contributor quorum
- ✅ Open source, MIT — see `LICENSE`
- ✅ OG image (`og.png`, 1200×630) visually references the bounty and writes "poidh bounty #1584"
  in the image; absolute `og:image` meta tags in `index.html`
- ✅ Link to the poidh bounty on the start screen, how-to screen and results screen
- ✅ All art/sound procedural in code — safe under the bounty's redistribution clause

## Run it

Open `index.html` in any modern browser, or serve the folder statically:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

No build step, no dependencies.

## License

MIT — see `LICENSE`. Pics or it didn't happen, so develop them.
