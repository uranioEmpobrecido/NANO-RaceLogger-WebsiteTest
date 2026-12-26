# NANO Volta Timer · website

The public website of the NANO Volta Timer, served by GitHub Pages at https://uranioempobrecido.github.io/NANO-RaceLogger-WebsiteTest/.

| Path | What |
|---|---|
| `/` | What the Volta Timer is and what it does, for the people who help test it (English) |
| `/es/` | The same page in Spanish |
| `/guide/`, `/es/guide/` | The tester guide: setting it up, driving, sending the sessions, what to tell us, updating (`/testing/`, its old address, sends you there) |
| `/about/`, `/es/about/` | Who we are: NANO Industries, an audio hardware maker in Valencia, and why it makes a lap timer (`Tools/make_about.py`) |
| `/try/`, `/es/try/` | TRY IT: the Volta Timer's own firmware running in the browser on three real recordings (`try/sim.wasm`) |
| `/viewer/` | The session viewer: the same page the device carries on its memory. It reads the sessions in the browser and sends them nowhere; under the map, Google's satellite (and the IGN's photos in Spain) |
| `/update/` | The firmware installer: updates a Volta Timer from Chrome or Edge over its USB cable, keeping its settings and cars |

**Generated: do not edit here.** Everything is built from the NANO-RaceLogger repository with
`Software/Web/Tools/make_site.py`; a change made here is lost at the next build.

Fonts: Chakra Petch, Inter and JetBrains Mono, SIL Open Font License 1.1 (`Fonts/`). The installer uses esptool-js (Espressif,
Apache 2.0, `update/Lib/`). The track data in the firmware: © OpenStreetMap contributors, ODbL 1.0.
