# Polar-Aero Omega Telemetry & Skyfield Constellation Engine (v3.0)
# Moteur de Télémétrie Polar-Aero Omega et Constellation Skyfield (v3.0)

---

## English

### Overview
`main.py` (v3.0) is a vectorized Python telemetry communicator and continuous loop orchestrator. It integrates:
- **Multichannel Signal Processing (`mne-python` & `scipy`):** Processes a 21-channel signal stream with bandpass filtering (`0.5–48.0 Hz`) and Welch spectral peak estimation.
- **Vectorized Algorithms (`numpy`):** Computes both `-> E21.X3BC2X-%--> + 21 * BD^2` and `-> 132.EmYY4Dd286+91-->` without Python loops.
- **Global Ice-Horizon & Grey-Sky Weather Modeling:** Tracks 10 high-latitude stations (Arctic, Sub-Arctic, Greenland, Siberia, and Antarctic) with modeled wind chill, grey-sky opacity, atmospheric moisture (RH%), and barometric pressure.
- **Skyfield Orbital Ephemeris:** Computes topocentric elevation, azimuth, range, and sub-satellite coordinates for TLE-defined satellites.
- **Google GenAI Integration (`google-genai`):** Evaluates rolling windows of telemetry via Gemini (`gemini-2.5-flash` by default) to generate concise atmospheric summaries and adaptive transistor duty-cycle shifts, with an automatic local heuristic fallback when no API key is set.
- **Persistence & Networking:** Publishes JSON payloads over a wildcard-bound local UDP socket (`0.0.0.0` -> `127.0.0.1:50505`) and logs data to SQLite (WAL mode), JSONL, and a rotating-style log file.

### Installation

```bash
pip install google-genai mne numpy scipy skyfield
