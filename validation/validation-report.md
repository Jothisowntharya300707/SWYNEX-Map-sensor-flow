# Validation Report - Task 1

| Case | Scenario | Expected Result | Observed Result | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| VC-01 | Valid rows in practice-data.csv | Passes schema & positive range | *Fill after check* | `evidence/vc01.png` |
| VC-02 | Missing/null value or gap | Flagged/quarantined without crash | *Fill after check* | `evidence/vc02.png` |
| VC-03 | Out-of-range spike / negative kW | Marked as anomaly, not summed | *Fill after check* | `evidence/vc03.png` |
