# Handoff: where the work stands

Moved here from a Claude chat session on 11 December 2026. Nothing below is committed yet; run `git status` to see it.

## The generator (the main piece)
- `live-v8.html` + `live/live-v7.js`: the latest generator. Each click (or Space/G) makes a new artwork from a new seed. Each seed picks one of 10 patterns (waves, vortex, twin vortices, burst, collision, shear bands, convection cells, turbulence, spiral, ring) plus traits. Time (1 to 100 μs) and temperature (MeV) sliders choose the moment; dependent mode follows the cooling law age ≈ 73 μs × (100 MeV / T)², independent mode holds a fixed temperature.
- Look: a glowing density field colored by temperature (blue-white, cream, orange near 155 MeV, red), quark trails in color-charge colors, white mesons and baryons.
- Capture PNG at screen, 2000 px or A2 300 PPI; SVG export of the line work for a plotter.
- Earlier versions are kept untouched: `live.html` (v1 animation), `live-v2.html` to `live-v7.html`.

## The rules
- `src/system.js` holds every rule. Added during the session: `createSim` (rules one step at a time), `drawState`, optional melting (rule 6), patterns and a steady current (rule 7, `flowAt`, `PATTERNS`), `createGluons`, and an exported stroke font `write`. The optional rules are off for the sheets.
- `config/params.json` has the dials; every `reason` field is blank for the student to fill in.

## The sheets
- `outputs/digital/001` to `012`: the 12-sheet linked series, seed 1. They still render byte-identical after all the rule changes.

## Running it
The pages load several files, so serve the folder: `python -m http.server 8000`, then open `http://localhost:8000/live-v8.html`.

## Known weak spots
1. Collision pattern collapses into two white-hot clumps.
2. Concentrated patterns (collision, burst, ring) glow flat white where particles pack.
3. Patterns fade at late times, so seeds look alike past about 40 μs.
4. About 50 quarks stay free when cold (real confinement allows none); no matter-antimatter imbalance.
5. Patterns, glow and the live pages go beyond identity.md and metaphors.md (which rejected glow); process.md needs the student's reasoning.
6. Open idea: make Generate favor the warm 15 to 30 μs band and the flowing patterns.

## Untouched by request
`system.md`, `manifesto.md`, and the writing files.
