# Validation plan

No automated tests have been run against original scripts because they are not yet imported.

| Test | Acceptance |
|---|---|
| Dual boot | Both OSs boot without USB (reported passed; capture reproducible evidence) |
| Sensor telemetry | Six categories return valid readings or explicit unavailable status (reported initial pass) |
| Python syntax | Original scripts compile without errors |
| SSH | Authenticated connection between owned nodes |
| Dashboard | Startup and live data verified; missing data labeled |
| Logging | Bounded retention and no secrets in output |

Record date, device, versions, command, expected/actual result and sanitized evidence.
