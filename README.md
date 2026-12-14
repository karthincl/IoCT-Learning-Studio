# IoCT Learning Studio

**Internet of Chemical Things: modular ESP32 labs, digital twins, chemical sensing, time-series data and process-risk learning.**

A research and education-oriented project inspired by the GT PCB controller and the patent [US10628720B2](https://patents.google.com/patent/US10628720B2/en), *Remote monitoring and controlling physical parameters of a material under transportation*, by Muthukumarasamy Karthikeyan and Renu Vyas (CSIR). The existing firmware demonstrates sensing, recording and connectivity; the laboratory examples and simulated digital twin extend those teaching concepts. This repository is **not a claim-by-claim implementation of that patent**, an industrial protection device, or a licensed open-hardware release. See [rights and release status](RIGHTS.md) and [laboratory safety](SAFETY.md).

## Start learning

- [Chapter-wise handbook and question bank](docs/README.md): 16 chapters, 106 MCQs with explanations and 39 descriptive questions with worked answers.
- [Eleven C++ laboratory sketches and setup instructions](firmware/README.md): open one numbered `.ino` folder in Arduino IDE.
- [Multi-user Learning Studio web edition](web/README.md): tutorials, assessments, learning reports, a faculty dashboard and one SQLite database.
- [Offline time-series analytics lab](analytics/README.txt): process a synthetic SD-card log, generate plots and train a simple forecasting model.
- [Technical documents and manuals](docs/reference/): editable 63-page Word handbook, technical report, PCB practical tutorial and web deployment guide.

## Architecture

```mermaid
flowchart TD
    A[Benign physical observations and synthetic gas signals] --> B[ESP32 educational firmware]
    B --> C[OLED / serial display]
    B --> D[RTC and SD CSV events]
    B --> E[Read-only private LAN JSON demo]
    E --> F[Python collector and SQLite snapshot history]
    G[Simulated or authorized readings] --> H[Learning Studio web app]
    H --> I[(Common classroom SQLite database)]
    D --> J[Offline analytics and chronological validation]
    F --> J
    J --> K[Research dashboard / instructional model review]
    K --> L[Human interpretation; no automatic process actuation]
```

The private-LAN digital shadow example and the web edition have **different API contracts**. The Pi collector polls the read-only sketch endpoint; the web edition accepts authorized JSON POSTs to `/api/ingest`. They are separate demonstrations, not a claimed end-to-end integration with the original PHP endpoints.

## Repository layout

| Directory | Contents |
|---|---|
| `firmware/` | Eleven stand-alone Arduino/C++ examples, local support headers, host mocked tests, Pi collector, simulation fixture and synthetic ML trainer |
| `web/` | FastAPI multi-user platform, JS/CSS frontend, empty curriculum seed, HTTP tests and setup commands |
| `analytics/` | Synthetic data generator, SD CSV parser, SQLite/time-series analysis, plots and reproducible example outputs |
| `docs/chapters/` | Markdown study chapters and question banks |
| `docs/tutorials/` | Individual step-by-step practical guides, linked to matching sketches |
| `docs/reference/` | Word handbook and PDF reports |
| `scripts/` | Offline validation of the repository content |
| `.github/workflows/` | Proposed CI workflow: host mocks, web regression and offline analytics |

## Eleven practical laboratories

| Module | Application | Evidence or execution mode |
|---|---|---|
| [01](firmware/01_Smart_Chemistry_Lab/) | Smart chemistry lab | DHT22/DS18B20 if fitted, OLED, serial output |
| [02](firmware/02_Process_Monitoring/) | Process monitoring | Difference and rate-of-change advisory only |
| [03](firmware/03_Precision_Agriculture/) | Agriculture/vertical farming | Climate readings, simulated soil index by default |
| [04](firmware/04_Environmental_Air_Quality/) | Environmental/air quality | Actual climate and explicitly synthetic gas/PM data |
| [05](firmware/05_Laboratory_Automation/) | Automation | Dry-run sequencer; physical outputs disabled |
| [06](firmware/06_Digital_Twin/) | Digital shadow and toy thermal estimate | Serial JSON; private LAN disabled by default |
| [07](firmware/07_Automated_Data_Acquisition/) | Data acquisition | Clock quality, structured SD CSV |
| [08](firmware/08_Predictive_Maintenance/) | Maintenance analytics | Simulated vibration feature / baseline |
| [09](firmware/09_AI_Chemical_Process_Research/) | ML inference | Generated model coefficients using synthetic inputs |
| [10](firmware/10_STEM_Interactive_Lab/) | STEM | Dry-run relay-bit logic |
| [11](firmware/11_Multi_Probe_Expansion/) | Multi-probe | ROM-identified 1-Wire probes if reviewed |

## Quick start without hardware

Requires Python 3.10+ and, for C++ tests, a C++17-compatible `g++`.

### 1. Check educational C++ logic

```bash
python firmware/tests/host_check.py
```

This checks host syntax and mock serial output, not an ESP32 core build. See [validation status](TESTING.md).

### 2. Run the simulated digital-shadow collector

In terminal A:

```bash
cd firmware
python support/twin_fixture.py
```

In terminal B, from the repository directory:

```bash
cd firmware
python support/pi_collector.py http://127.0.0.1:8080/api --db ioct_demo.sqlite --count 3 --interval 1
```

This loopback example only requires the Python standard library. The database is local and ignored by Git.

### 3. Run the web learning platform

```bash
cd web
python -m venv .venv
# Linux/macOS: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py init-db
python app.py create-admin instructor --name "IoCT Instructor"
python app.py serve --host 127.0.0.1 --port 8000
```

Open http://127.0.0.1:8000. The administrator password is entered interactively; there is no shipped password. See the [web README](web/README.md) for classroom setup, measurement ingestion, the dashboard, privacy and hosting limits. Do not expose an unencrypted local teaching service publicly.

### 4. Reproduce the offline analysis

```bash
cd analytics
python -m pip install -r requirements.txt
python analyze_ioct.py synthetic_sd_log.csv --out my_results --node-id demo
```

All included analytics examples are synthetic, not gas concentration measurements, validated process predictions or field sensor accuracy results.

## Hardware and safety boundaries

- Existing board interfaces were reconstructed from the supplied sketch. PCB CAD, schematics, Gerber files, component ratings and BOM were not supplied. [Firmware pin-map chapter](docs/chapters/03-pcb-electronics-interfaces-and-design-reconstruction.md).
- Compile in the correct ESP32 Arduino core with the library versions available on your teaching computer before using an instructor-reviewed bench. Never use host mocks as Arduino hardware libraries.
- Do not connect mains or process actuators; do not generate hazardous gases or bypass any independent safeguards. Real chemical sensing and industrial use require qualified instruments, engineering validation, approved safety procedures and institutional review.
- Entry points are deliberately local/read-only or dry-run as applicable. No secrets, real learner histories, actual credential-bearing original sketch, runtime web database or verified industrial safety logic are part of the repository.

## Research and release status

The aim is transparent, reproducible IoCT education and research. The patent is publicly referenced; the code, fabrication design files and license rights are distinct. No hardware-license grant, institutional approval, patent freedom-to-operate or industrial certification is asserted. The maintainer should confirm rights and the desired software, hardware and documentation licensing before enabling unrestricted public redistribution. [Contribution guidance](CONTRIBUTING.md).
