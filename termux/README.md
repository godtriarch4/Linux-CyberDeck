# Mobile diagnostics and telemetry

Galaxy S10 with Termux and Python is the mobile development node. Initial hardware telemetry coding is complete per maintainer report. Battery, accelerometer, gyroscope, magnetometer, pressure and light were reported successful after a gyroscope spelling correction.

Original Python files must be transferred from the device; filenames and contents should be verified before commit. No replacement implementation is presented as original code.

## Next steps
- Review and import actual scripts, excluding secrets and accidental typo files.
- Record Python and Termux API versions and sensor availability.
- Validate syntax and repeat each sensor test.
- Add structured timestamps, error handling and bounded logging.
- Verify authenticated cross-device communication.

Known warning: `Unsupported argument type: --el api_server_starttime` appeared despite successful readings. Root cause remains unresolved.
