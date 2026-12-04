# FuseRing Compass Devpost Submission

## Elevator pitch

FuseRing Compass turns an astrolabe-inspired keyring design into a measured parametric CAD artifact that judges can orbit, inspect, stress-check, and download in the browser. Its static inspector pairs exact STEP-derived geometry with a deterministic design-for-manufacture lab.

## Links

- Live Demo: https://aariv.xyz/fusering-compass/
- Repository: https://github.com/draarivpatel-ui/fusering-compass

## 30-second judge demo script

- 0-5 seconds: Open the live demo and press **Run 30s Judge Demo** once. The button is above the fold and drives the measured DFM engine rather than a canned animation.
- 5-12 seconds: Read the live proof card: it selects SLA tough resin at a 150 N carabiner pull, computes the governing safety factor and failure mode, mass, relief fidelity, PLA comparison, digest, and pass or check verdict.
- 12-20 seconds: Move to **DFM and lug mechanics lab**. The same state is already selected, so the process row, load chart, z-layer chart, URL hash, and digest all carry the proof scenario.
- 20-27 seconds: Compare the six-process table across polymer, resin, nylon, aluminum, and brass. Point out that every safety factor and mass value is recomputed from the STEP-measured lug and volume.
- 27-30 seconds: Finish with **Verify digest** or **1-unit tamper demo**. If time remains, run the in-page self-tests, inspect the Limits table, orbit the 3D view, and open the digest-stamped downloads.

## Inspiration

A small keyring is an approachable object, but it still contains real engineering decisions: material, wall thickness, lug ligament, hole placement, relief height, and manufacturing process. The project was inspired by making those decisions visible instead of hiding them behind an attractive render.

## What it does

FuseRing Compass presents a 62.5 x 54.0 x 4.5 mm astrolabe keyring with a 3 mm flat base, 1.5 mm raised relief, reinforced carabiner lug, and 6.5 mm through-hole. The browser inspector provides a WebGL 3D view, a STEP-derived plan view, limit margins, downloadable STEP/STL/SVG artifacts, and a DFM lab comparing PLA, PETG, SLA tough resin, SLS PA12, CNC 6061-T6 aluminum, and CNC C360 brass.

## How we built it

`generate_keyring.py` defines the base, relief rings, octagon, cross, lug, and through-hole in code with build123d on OpenCascade, then writes STEP and STL artifacts. `tools/inspect_cad.py` reads the STEP solid back into `assets/model.json`, so the page reports measured rather than typed geometry. The inspector is a static ES-module page using vendored three.js, self-hosted fonts, SVG charts, strict CSP, and a pure-JavaScript FIPS 180-4 SHA-256 implementation for canonical audit briefs.

## Challenges

The central challenge was keeping the visual object, CAD model, and measurements aligned. Curved plan geometry is approximated for display while mass, volume, hole size, and bounding boxes come from the exact STEP solid. The DFM lab also needed useful mechanical comparisons without pretending to certify a real load-bearing part. Strict offline operation, CSP-safe module loading, keyboard access, and mobile-friendly charts added further constraints.

## Accomplishments

- Exact STEP-derived measurements drive the 3D inspector, plan view, limits table, and DFM lab.
- Six fabrication processes are compared across mass, ligament area, bearing, tear-out, net-section safety factor, envelope margin, and relief fidelity.
- The same canonical SHA-256 digest stamps the on-page fingerprint and JSON, CSV, and Markdown exports.
- The browser runs 27 deterministic self-tests; the repository-level `npm test` suite covers 406 checks.
- The page is self-hosted under a strict CSP with no inline scripts, no external runtime assets, and a Plan fallback when WebGL is unavailable.

## What we learned

Measured data is more persuasive than a polished screenshot. Round-tripping the STEP file into a JSON model exposed details that a hand-written specification could easily drift away from. We also learned that a compact engineering explanation, such as a load slider tied to safety factors, makes CAD more approachable to non-specialist judges.

## What's next

Next steps are physical print validation, stress-concentration refinement around the lug, additional process materials, tolerance guidance for specific printers, and optional lightweight variants. A future version could compare measured deflection or mass after printing with the browser predictions.

## AI assistance disclosure

AI pair-programming tools assisted with implementation drafting, code review, regression-test design, and documentation editing. The author directed the architecture, reviewed the changes, and retained responsibility for the final artifact and its verification.

## Local verification

Run the exact verified test command from the repository root:

```sh
npm test
```

`package.json` maps that command to `node --test`.
