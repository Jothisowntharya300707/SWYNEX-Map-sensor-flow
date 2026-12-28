# Validation Report - Task 1

| Case | Scenario | Expected Result | Observed Result | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| VC-01 | Nominal power rows (`practice-data.csv`, rows 2-26) | `sensor_id` present, `watts` > 0, valid schema | `SENSOR-0` present and `watts` in 79-491 range, but schema/alignment fails | `evidence/vc01-rows.png` |
| VC-02 | Timestamp formatting / truncation check | Full ISO/UTC timestamp without truncation | Column A shows truncated `2026-01-0` in Excel view | `evidence/vc02-timestamp.png` |
| VC-03 | Column shift / `voltage` & `status` check | `voltage` numeric (~grid range), `status` state label | `voltage` has 3-11; `status` has `open`/`pending`/`closed` (shifted) | `evidence/vc03-shift.png` |
