# [Staging Milestone] Guest 1-tap Endless, 0.6x endless damage, smoothed steering, per-ordinal billboard rotation (prod untouched)

Go Go Gone endless racer — staging milestone bundle, 2026-12-11. **Staging only; production untouched.** Playable staging build: https://willowy-malasada-2c1613.netlify.app/

All metrics below are recorded staging telemetry from sample runs, not production guarantees.

## Bundle (hashes verified in staging)

- **Guest PLAY** (`game.js` 2716577d): 1-tap PLAY ENDLESS AS GUEST on a fresh profile; driving active in 5.57s from page load in the recorded run, which then reached 1,587m at observed speed 311 with 0 page errors in that run. Memory-card/save-driver prompt deferred to finish; ranked/multiplayer gates intact (START still gates to registration). Re-verified this cycle: guest driving in 3.22s, 1,728m, observed speed 312, 0 page errors, house billboard visible/readable in frame.
- **Endless-only damage 0.6** (`driving-experience.js` f80c5c6f): damage multiplier 0.6 applied to endless only (tour 1.43 / competitive 1.0 spot-checked unchanged in staging). Sample runs: 12.6km / 3 hits -> hp 75.7; 12.9km / 5 hits -> hp 66.5; prior sample 11.9km / 5 hits -> hp 40.9. Sample comparison, not a balance guarantee.
- **Smoothed keyboard steering** (in `game.js` 2716577d): attack 16 / release 11 exponential smoothing, camera target clamp 0.62. Single recorded input trace rose 0.234 @ 91ms -> 0.976 @ 292ms. 11.9km sample runs, observed max speed 312; endless speed ceiling ~312 unchanged.
- **Per-board sponsor rotation** (`sponsor-billboard.js` 6994e3a2): sticky per-ordinal assignment. Synthetic 3-creative pool: 18 ordinals B-C-A, 0 mid-pass swaps under steady-state synthetic pool, 0 consecutive-same; house fallback 10/10 checks. Billboard v1.6 visible in 440/440 sampled staging frames (0 culled, readable median 2.7s during cruise sample).

## Caveats

- Live sponsor feed creative is **not verified** in the sandbox — house fallback is proven, rotation proof is synthetic only. Players may see house fallback art; that is not broken ad ops.
- Feed arriving mid-pass is not frame-proven.
- These are staging hashes, not prod release tags. Production promotion is a separate decision.

## Next

Targeted staging pass forcing a live sponsor-feed arrival mid-pass (0 mid-pass swaps, prod-matching CORS/CSP), then freeze hashes for the prod-promotion decision.
