# Engineering roadmap

Status is based on maintainer reports; completion requires recorded evidence.

## Foundation
- [x] Ubuntu on T14 Gen 5, Gen 1 and Surface Pro
- [x] Gen 5 native Ubuntu / Manjaro KDE dual boot without USB
- [x] Galaxy S10 Termux environment and initial hardware telemetry coding
- [ ] Import and review original Python scripts
- [ ] Record OS versions, partition layout and reproducible tests

## Mobile and interface
- [ ] Resolve Termux API warning and add regression tests
- [ ] Implement continuous telemetry logging and retention
- [ ] Implement Blood Moon console startup and dashboard
- [ ] Establish authenticated SSH between owned nodes
- [ ] Centralize telemetry with timestamps and device identifiers that do not expose private information

## Embedded and physical build
- [ ] Configure Raspberry Pi 5 and AI HAT+ 2
- [ ] Program ESP32-S3 and validate sensor interfaces
- [ ] Measure components, design CAD enclosure, validate power and cooling
- [ ] Prototype controller and robotics integration with fail-safe stop
- [ ] Explore private VPN and lawful radio communications

## Release gates
v0.1.0: original scripts imported, documentation reviewed, baseline tests recorded. Later releases require tested integration; no release is claimed yet.
