# SWYNEX-Map-sensor-flow

Swynex Technologies IoT Internship - Task 1: Map sensor flow (simulated energy monitoring).
Synthetic/fictional inputs only; no real client systems, credentials, or PII.

## Architecture (Sensor -> Storage -> Display)
Sensors (CT/Current, Voltage, Power Meter)
  -> Edge Gateway (sampling, UTC timestamping, buffering, unit normalization)
  -> Ingestion & Validation (MQTT/REST, schema & range checks)
  -> Storage (Time-Series DB + Archive)
  -> Display & Alerts (Dashboard, anomaly flags)

## Assumptions & Limitations
- Simulated data only; physical calibration drift is conceptual.
- Network dropouts assume local buffering and retry.
- Clock sync assumes UTC normalization.

## Validation Summary
See `validation/validation-report.md` for VC-01, VC-02, and VC-03.
