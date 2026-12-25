# Autonomous Pilot — Freeware Edition

**Gate-to-gate autonomous flight for Microsoft Flight Simulator 2024.**
Built by [rird.ai/autonomouspilot](https://rird.ai/autonomouspilot) · Freeware · Closed-source · No Python, no Node.js, no installer, no API key required.

![Autonomous Pilot panel](screenshot.png)

## What it does

Autonomous Pilot connects to MSFS 2024 over SimConnect, reads live aircraft state, and flies the aircraft autonomously from gate to gate — takeoff, climb, cruise, descent, approach, flare, rollout, and taxi.

- **Supported aircraft:** Airbus A320 family (A320neo V2, A320neo, A321neo; incl. iniBuilds/FlyByWire/Fenix A320 variants) and Cessna Citation CJ4
- **Support / contact:** roman@rird.ai (developer, Rird.Ai)
- **Flight-tested on:** iniBuilds A320neo V2, default A320neo and Cessna Citation CJ4; FlyByWire / Fenix A320 variants share the A320 profile
- **Worldwide coverage:** 40,800+ MSFS 2024 airports across all continents
- **Zero setup:** unzip, start MSFS with the aircraft ready to fly, double-click `AI-Pilot-Freeware.exe`
- **No AI key needed:** uses free public aviation feeds (weather, runways, terrain, OSM taxiways) plus the bundled airport database
- **Hand-off at any time:** press *Take controls* to fly manually, *Resume Autonomous* to hand control back
- **Safe failure:** unsupported aircraft displays "Cannot fly" instead of guessing

## How it works

- **Energy (TECS):** throttle manages total energy; pitch trades it between speed and altitude.
- **Control laws (PID, gain-scheduled):** vertical speed, glideslope, centerline, flare, rollout.
- **State machines:** step through each phase of flight.
- **Guards:** flight envelope, altitude floor and terrain limits.

## Download

Get the latest release:

**https://github.com/0xb00c/autonomous-pilot/releases/latest**

File: `RirdAi-AI-Pilot-Freeware-v1.0-win64.zip` (87.93 MB) · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC` · SHA-256: `db60b5ab7498b883c8d616f6ef3dcaf98ca307766e7f2cce66085d253416b5db` · Updated: `2026-12-25 00:30 UTC`

### Quick start

1. Unzip the archive anywhere on your PC (e.g. `Desktop\AI-Pilot-Freeware`).
2. Start MSFS 2024 and load an Airbus A320 family (A320neo V2 / A320neo / A321neo) or Citation CJ4 at any airport (on the runway or ramp, engines running).
3. Double-click `AI-Pilot-Freeware.exe`. The Autonomous Pilot panel opens; wait a few seconds for live SimConnect to connect.
4. Enter any destination ICAO code (e.g. `EGLL`, `LFPG`, `RJTT`, `OMDB`, `YSSY`, `KSEA`, `CYXX`) and press **Fly!**
5. Close the panel when done — all background processes exit cleanly.

## License

Closed-source proprietary freeware for **personal, non-commercial Microsoft Flight Simulator use only**.
Not for real-world aviation. See [EULA.txt](EULA.txt) and [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).

This repository hosts the release binaries and documentation only. The application source and flight-control algorithms are not published.

Uses OpenStreetMap data © OpenStreetMap contributors (ODbL), METAR from aviationweather.gov, elevation from AWS Terrain Tiles / Open-Meteo. Not for real-world aviation; simulation only.
