# Pendulum Clock Automation

## 🎯 Flowchart 

```mermaid
flowchart TD

%% Nodes
A([START]):::start --> B[Initialize System<br>Sensor , Stepper]:::process
B --> C[Clock Running Mode<br>Weight falling + Escapement Ticking]:::process
C --> D[Read Sensor<br>Distance of weight]:::process
D --> E{Is Weight Low?<br>Distance < Threshold}:::decision

E -- ❌ NO --> C
E -- ✅ YES --> F[Activate Stepper<br>Release Pawl]:::action
F --> G[Move Pawl<br>Lift Weight  via Gear train]:::action
G --> H{Has Weight Reached top position}:::decision

H -- ❌ NO --> G
H -- ✅ YES --> I[Stop Stepper Motor<br>Disengage Pawl]:::stop
I --> J[Update Display<br>Time/Power level/Status]:::action
J --> K[Return to Clock Mode]:::process
K-->C

%% Styles (Colors)
classDef start fill:#00ffcc,stroke:#000,stroke-width:2px;
classDef process fill:#66ccff,stroke:#000,stroke-width:2px;
classDef decision fill:#ffcc00,stroke:#000,stroke-width:2px;
classDef action fill:#ff9966,stroke:#000,stroke-width:2px;
classDef stop fill:#ff6666,stroke:#000,stroke-width:2px; 
classDef decision fill:#ffcc00,stroke:#000,stroke-width:2px;