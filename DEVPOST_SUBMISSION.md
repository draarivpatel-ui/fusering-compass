# FuseRing Compass Devpost Submission

## Elevator pitch

FuseRing Compass turns an astrolabe-inspired keyring design into a measured parametric CAD artifact that judges can orbit, inspect, stress-check, and download in the browser. Its static inspector pairs exact STEP-derived geometry with a deterministic design-for-manufacture lab.

## Links

- Live Demo: https://aariv.xyz/fusering-compass/
- Repository: https://github.com/draarivpatel-ui/fusering-compass

## 60-second judge demo script

- 0-10 seconds: Open the live demo. Point to the **Size**, **Key hole**, and **Solid valid** tiles: the measured model is 62.5 x 54.0 x 4.5 mm with a 6.5 mm through-hole and one valid solid.
- 10-20 seconds: Switch between the **3D** and **Plan** tabs. In 3D, use **Iso**, **Top**, **Front**, **Side**, and **Wireframe**; drag to orbit and scroll to zoom. In Plan, point out the measured outline and hole label.
- 20-30 seconds: Move to **Limits**. The table compares measured length, width, height, and hole diameter against the 80 x 80 x 6 mm envelope and 5 mm minimum hole, with explicit margins.
- 30-42 seconds: In **DFM and lug mechanics lab**, drag **Carabiner pull load** to 90 N or type 90 in the number field. Choose **CNC 6061-T6 Aluminum** in **Process**. The six-process table, load-vs-safety-factor chart, and z-layer mass chart update together.
- 42-52 seconds: Click **Verify digest**, then **1-unit tamper demo**. The first reports that the recomputed SHA-256 equals the stamped digest; the second shows that a +1 N load change is detected.
- 52-60 seconds: Click **Run self-tests**. The page reports 27/27 deterministic checks pass. Finish at **Downloads**, where STEP, STL, SVG, the generator script, and the reference render carry browser-computed SHA-256 values.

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
