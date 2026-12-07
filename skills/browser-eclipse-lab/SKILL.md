---
name: browser-eclipse-lab
description: Build, verify and ship an in-browser solar/lunar eclipse predictor (lunar theory, eclipse geometry, world-map lab, 3D view) validated against NASA's eclipse catalog. Use when asked to predict eclipses without an API, add an eclipse feature to a space/astronomy app, or reproduce the Cosmoscope Eclipse Lab. Works for any LLM agent with a shell, Node.js and a headless browser.
version: 1.0.0
source: github.com/Genovese-Felipe/NASA-APIs-Fable5 (PR #2, merged 2026-11-18)
license: MIT (code); data credits below
---

# Browser Eclipse Lab — step-by-step skill

**Goal:** compute every solar and lunar eclipse in a time window *inside the browser*,
draw it on a world map, link it to a 3D scene, and prove it matches NASA.

![Process overview](images/00-process.png)

Reference implementation (read these files when you need exact code):

| File | Role |
|---|---|
| `js/lunar.js` | Moon (ELP-2000/82 truncated, Meeus ch. 47), ΔT, precession, GMST |
| `js/eclipses.js` | Sun–Moon geometry, eclipse search, paths, durations, local circumstances |
| `js/eclipselab.js` | Panel list + map modal (playback, max field, PNG export, Watch in 3D) |
| `js/worldmap.js` | Natural Earth 110m coastlines/borders, delta-encoded |
| `tests/fixtures/nasa-eclipses-2026-2030.json` | Ground truth |
| `tests/unit/eclipses.test.mjs`, `lunar.test.mjs` | Validation |
| `tests/e2e/smoke.mjs` | Real-browser checks |

Requirements: Node ≥ 20, Playwright + Chromium (for e2e), ffmpeg (optional, for video).

---

## Step 1 — Fix the ground truth first

Transcribe NASA's catalog (eclipse.gsfc.nasa.gov, F. Espenak) for your window into JSON:
date, **TD** time of greatest eclipse, type (T/A/H/P for solar; T/P/N for lunar), gamma,
magnitude(s), central duration, greatest-eclipse lat/lon. Record the source URL and retrieval date in the file.

*Why first:* every later step is judged against this. Without it you cannot tell a bug from a model limit.

## Step 2 — Moon position (`lunar.js`)

1. Implement Meeus ch. 47 (Tables 47.A/B: 60 lon/dist terms, 60 lat terms, A1–A3, E factor).
2. Verify against Meeus example 47.a: 1992-04-12 0h TD → λ 133.162655°, β −3.229126°, Δ 368409.7 km.
3. Precession of ecliptic coordinates (Meeus 21.7) to move of-date ↔ J2000; check example 21.c.
4. GMST (Meeus 12.4), check example 12.b.
5. **ΔT = TT − UT:** observed table 1990–2025, then the *full* Espenak–Meeus piecewise polynomials
   (1600, 1700, 1800, 1860, 1900, 1920, 1941, 1961, 1986, 2005…), and blend 2025→2050 smoothly
   into the 2050–2150 formula. Test continuity at every segment boundary.

> Pitfall found in review: using one polynomial for 1900–1990 made ΔT wrong by up to 2.8 h and moved 1973's eclipse 15° west.

## Step 3 — Sun and reference frames

* Earth = Earth–Moon barycentre − μ·Moon, μ = 1/(1+81.30056) (JPL/Standish elements give the barycentre).
* Sun geocentric = −Earth, precessed to date, plus annual aberration −20.4898″/R.
* Work in **equatorial of-date, km**. Rotate to Earth-fixed with GMST.

## Step 4 — Find eclipses

1. Step through mean new/full moons (synodic month 29.530588861 d).
2. Around each, minimise |gamma| (solar) or Moon–shadow separation (lunar) by golden-section search
   over **±0.9 d** (true syzygy can be 0.59 d from the mean phase; ±0.6 d is too tight).
3. Reject when the axis misses Earth: test against Earth's *flattened* outline in the fundamental plane
   (stretch the north component by 1/ρ, ρ = √(1 − e²·cos²δ)).

![Eclipse list](images/02-eclipse-list.jpg)

## Step 5 — Solar geometry (Besselian style)

* Shadow axis a = unit(Moon − Sun). gamma = closest approach of axis to Earth's centre / Earth radius, signed north.
* Cone radii: penumbra L1 with k = 0.2725076; umbra/antumbra L2 with **k = 0.272281** (NASA's limb-valley value).
* Intersect the axis with the **WGS-84 ellipsoid** → central point; `l2 > 0` total, `< 0` annular.
* Path width: support width of the umbral footprint ellipse perpendicular to the track.
* Duration: bisect 2nd/3rd contacts at the greatest-eclipse point.
* **Hybrid:** also bisect the exact first/last instants the axis touches Earth and test l2 there
  (2013-11-03 and 2023-04-20 are annular only for seconds at the ends).
* Lunar: Danjon enlargement (1 + 1/85)·(1 − f/2) of Earth's parallax; umbral/penumbral magnitudes and contacts.

## Step 6 — Validate (gate for everything)

```bash
node --test tests/unit/*.test.mjs
```
Tolerances used: time < 90 s, gamma < 0.002, magnitude < 0.004, duration < 3 s, place < 1°.
Achieved: **24/24 eclipses 2026–2030, time ≤ 53 s, gamma ≤ 0.001, magnitude ≤ 0.002, duration ≤ 1 s, place ≤ 0.5°**,
plus 1973, 2013, 2017, 2023, 2024 outside the window.

![Comparison with NASA](images/05-nasa-compare.jpg)

## Step 7 — The map lab UI

1. Equirectangular canvas 1600×800; Natural Earth 110m land + borders (delta-encoded, ~43 KB).
2. Night shading from the subsolar point; obscuration field from `localSolar()` on a 2° grid (16 200 points).
3. Central line + north/south limits; ★ at greatest eclipse; red dot where the axis meets the ground.
4. Time slider + Play: keep time in a **float** variable (a range input with step 0.5 silently stalls short eclipses).
5. "Maximum eclipse" field: build in ~30 ms slices, cache per eclipse (synchronous build froze the page 7 s).
6. While the modal is open, a **capture-phase** keydown handler owns the keyboard (Escape closes only the lab; app shortcuts suppressed; Tab trapped; focus restored).
7. Localise every label, including aria-labels.

![Lab UI](images/07-lab-ui.png)
![Shadow sweep](images/03-shadow-sweep.jpg)
![Maximum field](images/04-max-field.jpg)

## Step 8 — Link to the 3D scene

* `jumpTo({ms, bodyKey, scale:'true', closeUp})`: set time, true scale, select Earth (solar) or Moon (lunar),
  and place the camera a few radii out **on the Sun's side** — otherwise the shadow is invisible.
* Shader: Earth's share of solar occlusion (`gEarthShadow`) tints the Moon red **only in the umbra**.
* In inflated "showcase" scales, rebuild true Earth–Moon proportions (radii, Sun direction, Sun disc) for that pair,
  or the Moon turns red every full moon.

![Ray-traced shadow](images/06-ray-traced-3d.jpg)
![Blood-moon check, both scales](images/08-blood-moon-check.png)

## Step 9 — Adversarial review

Spawn 3 independent reviewers (math, UI, rendering) with the code but *not* your conclusions.
Ask for CONFIRMED (reproduced) vs PLAUSIBLE findings. Fix every confirmed one, add a regression test, rerun Step 6 and Step 10.

![Mobile check](images/09-mobile-check.png)

## Step 10 — Ship

```bash
node scripts/build-artifact.mjs      # single-file builds, duplicate-name guard
node tests/e2e/smoke.mjs             # 24 checks in headless Chromium
SHOTS=1 node tests/e2e/smoke.mjs     # regenerate README screenshots
```
* CI: pin the runner (`ubuntu-24.04`) — Playwright 1.56 cannot install on Ubuntu 26.04.
* Claude artifacts: route file saves through the `downloads` capability (plain downloads are blocked there).
* Optional video: freeze the app's `requestAnimationFrame` during 2D scenes, screenshot frames, `ffmpeg -framerate 30`.

![Title card](images/01-title.jpg)

## Known limits
* Planet elements (Standish) are valid 1800–2050; accuracy degrades beyond.
* The 3D Earth uses procedural continents, so the 3D shadow does not sit on real geography (the 2D map does).
* Never present predictions as safety-grade; always tell users to use certified eclipse glasses.

## Credits
Meeus, *Astronomical Algorithms*; ELP-2000/82 (Chapront-Touzé & Chapront); Espenak & Meeus ΔT; NASA Eclipse Web Site;
IAU WGCCRE poles; Natural Earth (public domain) via world-atlas (ISC).
