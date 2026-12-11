# Go Go Gone — sponsor billboard milestone (2026-12-11)

Endless-mode playtest found the sponsor billboard was **never visible in
gameplay**: with `ROAD_SCALE 2.4` in gameplay, the board geometry was culled
at every distance, so no sponsor impression could ever happen in endless.

## Council
The finding went to the AI council with full context. Grok and Gemini
(Gemini Task) both returned usable geometry guidance; the fix below follows
the Gemini decouple/clamp approach.

## Fix v1.6 (staging only)
- Billboard geometry decoupled/clamped so the panel stays on-screen in
  both orientations.
- `SPACING 600`, draw range z 220–1400.
- Syntax checked, numeric sweep on-screen in both orientations.
- Last-known-good `sponsor-billboard.js` backed up before the change.
- **Staging only — production untouched.**

## Re-playtest
- Board visible in **every gameplay frame**; 440 geometry samples drawn,
  **0 culled** (v1.5 culled at every z).
- 17 board-targeted captures, both sides, nearest board z 417–725.
- Readable duration at cruise (no boost): panel width ≥180 canvas px for
  **median 2.7s** per board (range 1.9–3.7s); 0 page errors.
- Caveat: the near panel is viewport-clamped and can sit over the outer
  lane(s) briefly (traffic draws over it, so hazards are never hidden);
  cap tuning is the next pass.

## Honest caveats
- **Feed creative unverified**: the live billboard feed could not be
  reached from the playtest sandbox, so only the house board
  ("SPONSORED / GO GO GONE") was exercised. Image-ad creative still needs
  a live-feed verification before sponsor impressions are called done.
- Production is untouched; this ships only after the cap tune and the
  live-feed check.

Live game: https://willowy-malasada-2c1613.netlify.app/
