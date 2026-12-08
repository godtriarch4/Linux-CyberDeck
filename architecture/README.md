# Architecture

The project is a modular computing ecosystem, not a custom Linux distribution.

```mermaid
flowchart TD
 S[Galaxy S10 / Termux telemetry] -. planned secure transport .-> W[T14 Gen 5 / Ubuntu and Manjaro]
 W -. planned .-> D[Blood Moon dashboard]
 W -. planned .-> P[Raspberry Pi 5 / edge AI]
 W -. planned .-> E[ESP32-S3 / sensors]
 E -. future .-> R[Robotics]
```

The S10 and Gen 5 operate locally; dashed links are proposed, not verified. Use a versioned telemetry schema, authenticated transport, local buffering and explicit node roles. Evaluate failure modes and privacy before connecting devices.
