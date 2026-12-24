# IntelliMake Station 7 — Digital Automation Training Center

**Gelisa Pace | IE 6000 | Wayne State University**

An educational website documenting a hands-on additive manufacturing workstation and its role in the IntelliMake production cell.

## Live website

- [IntelliMake Station 7](https://jolly-cucurucho-81b199.netlify.app/)
- [M3 — Program](https://jolly-cucurucho-81b199.netlify.app/#m3-program)
- [M4 — Agentify](https://jolly-cucurucho-81b199.netlify.app/#agent-lab)

## Module scope

- **M1:** Original Prusa XL machine research and production-cell concept.
- **M2 — Operate:** Bambu Lab X1 Carbon with AMS; setup, calibration, printing, abnormal conditions, shutdown and supporting operating documents.
- **M3 — Program:** Bambu Lab X1 Carbon; manufacturing program development, G-code interpretation, baseline and optimized profiles, physical trials and inspection.
- **M4 — Agentify:** Original Prusa XL+ five-tool machine agent, animated local simulation, human approval, task validation, and fault handling. A proposed MQTT bridge is mock tested; the physical cube and live MIX integration remain unverified.

## M3 manufacturing programs

The `m3/` directory contains the Bambu Studio project files and sliced program packages:

| Version | Project | Sliced program |
| --- | --- | --- |
| V1.0 baseline | [3MF](m3/M3_V1.0_Baseline_X1C.3mf) | [G-code 3MF](m3/M3_V1.0_Baseline_X1C.gcode.3mf) |
| V2.0 optimized | [3MF](m3/M3_V2.0_Optimized_X1C.3mf) | [G-code 3MF](m3/M3_V2.0_Optimized_X1C.gcode.3mf) |

Both Benchy trials completed using black PLA. The combined changes from 0.20 to 0.24 mm layer height and 15% to 10% sparse infill reduced the machine-displayed duration from 38 to 34 minutes (10.53%). The baseline sample had better overall visual quality. There was one physical trial per version; repeatability and dimensional acceptance are not yet established. Filament masses are estimates, not scale measurements.

The documented physical transfer workflow used microSD. Wireless transfer is a follow-up improvement, not a completed validation. The included files are laboratory evidence, not blanket permission to run machine commands: verify the printer profile, material, plate, settings, safety conditions and instructor authorization before operating equipment.

## M4 machine agent

- [Interactive animated console](m4/M4_Station7_Animated_Agent_Console.html)
- [Narrated demonstration](m4/M4_Station7_Narrated_Demonstration.mp4)
- [Technical report and reflection](m4/M4_Station7_Technical_Report_and_Reflection.pdf)
- [Complete agent source and test package](m4/M4_Station7_Complete_Agent_Source.zip)
- [Agent test results (12/12)](m4/test-results.json) and [mocked MQTT adapter checks (8/8)](m4/mqtt-test-results.json)
- [Draft knowledge objects](m4/knowledge-objects.json) and [MQTT integration handoff](m4/INTEGRATION.md)

The virtual print and reported telemetry are illustrative. No physical print, live printer control, MQTT wire handshake, or instructor approval is claimed.

## Website source and local viewing

- `index.html` — training content and interface
- `style.css` — visual styling and responsive layout
- `script.js` and `training.js` — interactive learning features
- `m2/` — operating documents, photos and videos
- `m3/` — manufacturing programs and physical-validation photos
- `m4/` — animated agent, demonstration, report, source and test artifacts

Keep the folder structure intact. For local viewing, serve this directory from a static web server, for example:

```sh
python -m http.server 8000
```

Then open http://localhost:8000. The site can also be hosted by Netlify as a static website.

The M2 video `m2/demo-4525.mp4` was re-encoded for browser-based source uploads; the M1–M3 source and evidence are otherwise retained in the M4 update.
