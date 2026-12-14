# Laboratory safety and correct interpretation

- Teaching activities: room-condition observations, software-only/dry-run actuation, simulated gas and vibration data, mock C++ tests, loopback HTTP, and offline analytics. Keep real equipment disconnected; no mains or hazardous actuation exercises.
- Verify the exact board, module power, signal conditioning, actual wiring and pin compatibility in a qualified low-voltage educational setting before uploading to real hardware. No target build or board operation is claimed by host testing.
- Do not intentionally make or release hazardous gases, dust, smoke or vapours. Real chemical sensors require suitable instrument selection, manufacturer guidance, calibration, and qualified review. Educational values are not exposure or emergency thresholds.
- Never credit the PCB, Wi-Fi, database, web service or synthetic model as a certified or independent safety function. Real industrial use needs qualified process-safety, functional-safety, cyber and instrumentation assessment.
- Use isolated local teaching networks and authorized accounts. Do not expose board HTTP directly to the Internet. Do not commit tokens, passwords, PII, runtime databases or actual facility logs.
- Treat missing, stale and simulated measurements explicitly, distinguish control requests from verified physical feedback and label model output as an estimate. A missing measurement is not a safe condition.

See [CPI risk assessment chapter](docs/chapters/13-chemical-process-industries-risk-assessment-and-gas-aware-analytics.md) and [bibliography](docs/chapters/16-glossary-source-map-and-bibliography.md).
