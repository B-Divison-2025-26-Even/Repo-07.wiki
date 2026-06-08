## Pinwheel Flowchart

```mermaid
flowchart TD
    A[START] --> B[Power Supply ON]
    B --> C[Initialize ESP8266 / ESP32]
    C --> D[Connect to WIFI Network]
    D --> E[Synchronize Time using NTP Server]
    E --> F[Read Current Time]

    %% Mechanical Path
    F --> G[Drive Servo / Stepper Motor]
    G --> H[Rotate Spur Gear Train]
    H --> I[Rotate Pinwheel - Escape mechanism]
    I --> J[Escapement Controls Motion]
    J --> K[Pinwheel Escapement Gives Periodic Impulse to Anchor]
    K --> L[Anchor Oscillates]
    L --> M[Update Time]
    M --> N[Pendulum Oscillates]
    N --> O[Display Time - LCD]

    O --> P{Power Available?}
    P -- NO --> Q[STOP]
    P -- YES --> F
