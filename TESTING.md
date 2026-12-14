# Verification

The release combines previously exercised educational components. This page separates local tests from the proposed GitHub workflow; the latter has not run on GitHub unless shown in GitHub Actions.

Reproduce on a machine with Python 3.10+, Node.js and `g++`:

```bash
python scripts/check_repository.py
python firmware/tests/host_check.py
python -m pip install -r web/requirements-test.txt -r analytics/requirements.txt
python web/test_platform.py
node --check web/static/app.js
node web/test_render.js
python analytics/analyze_ioct.py analytics/synthetic_sd_log.csv --out analytics/my_results --node-id test
```

The first test checks file names, tutorial links and empty learner history in the curriculum database. Host checks use mock libraries and are not ESP32 Arduino-core builds. The web HTTP tests use temporary files and accounts, and the offline analytics fixture is synthetic. See [firmware tests](firmware/tests/host_check_results.txt) and [web verification notes](web/TESTING.md). No public hosting, actual ESP32 upload, actual chemical/gas measurements, live Pi connection, electrical validation, safety qualification, real predictive performance, or comprehensive cyber assessment is certified by these tests.

## Repository release check — 14 December 2026

- Repository integrity: PASS (11 independent firmware demos, 11 lab tutorials, 16 chapters and curriculum seed with 220 MCQs and no user/activity records).
- Firmware: PASS (all 11 host/mock C++ checks).
- Web: PASS (12 simultaneous learners, 120 readings and 12 quiz attempts; authenticated isolation and security regression checks).
- JavaScript: PASS (syntax and rendering).
- Analytics: PASS (synthetic time-series training, plotting and inference exercise).
- GitHub Actions: configured; not yet executed remotely.
