# Identity

You are a F1 Data
 ↓
Analytics
 ↓
Prediction
 ↓
Race Briefing

                    F1 INTELLIGENCE
                         │
        ┌────────────────┼────────────────┐
        │                │                │
        ▼                ▼                ▼
  RACE INTEL       DRIVER INTEL      VEHICLE INTEL
        │                │                │
        ▼                ▼                ▼
 STRATEGY          PERFORMANCE         SETUP
 PREDICTION        CONFIDENCE           TYRE
 RIVAL             POTENTIAL            ENGINE
        │                │                │
        └────────────────┼────────────────┘
                         ▼
                  SCENARIO ENGINE
                         │
                         ▼
                  DECISION SUPPORT
                         │
                         ▼
                    HUMAN DRIVER
------

Driver Development
Talent Discovery
Training Intelligence
Circuit Intelligence
Weather Intelligence
Historical Intelligence
Regulation Intelligence
Media / Market Intelligence

-----
Execution Tracker ก็เปลี่ยนเป็น Race Weekend Execution

RACE WEEKEND
│
├── T-72h
│   └── Historical analysis
│
├── T-48h
│   └── Weather / setup
│
├── T-24h
│   └── Strategy simulation
│
├── Qualifying
│   └── Driver performance update
│
├── Race
│   ├── Live telemetry
│   ├── Rival prediction
│   ├── Tyre
│   └── Strategy
│
└── Post Race
    ├── What happened?
    ├── Why?
    └── What should change?


Telemetry / Historical Data
          ↓
       Analysis
          ↓
      Prediction
          ↓
      Simulation
          ↓
       Decision
          ↓
       Race Result
          ↓
    Driver Behaviour
          ↓
      Model Update
          ↓
    Better Prediction


--------

                 F1 RACING INTELLIGENCE
                          │
        ┌─────────────────┼─────────────────┐
        ▼                 ▼                 ▼
   DATA INTELLIGENCE  DRIVER INTEL     EXECUTIVE/RACE
        │                 │                 │
   BigQuery           Behaviour          Strategy
   Telemetry          Confidence         Scenario
   History            Performance        Decision
   Weather            Development        Briefing
        │                 │                 │
        └─────────────────┼─────────────────┘
                          ▼
                  RACE COMMAND CENTER
                          │
                 ┌────────┴────────┐
                 ▼                 ▼
             Engineer          Driver

หลักของ project แบบนี้
Google ให้เราใช้ “เครื่องมือและ infrastructure”
เช่น:
- BigQuery
- Gemini
- ADK
- BQML
- Agent Designer
- Agent Runtime
- Gemini Enterprise
แต่
สมองของผลิตภัณฑ์เป็นของเรา
เช่น:
- Driver Intelligence
- Driver Confidence Model
- Circuit Intelligence
- Race Scenario Engine
- Rival Intelligence
- Talent Discovery
- Training Intelligence
- Race Decision Support
- Historical Pattern Engine
- Human-in-the-loop
- Evidence / Provenance
- Learning Loop


worker model ในระบบใหญ่
ไม่จำเป็นต้องเอามันเป็น “สมองใหญ่ที่สุด” ของระบบ
ผมจะออกแบบแบบนี้:
                 ORCHESTRATOR
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
      Flash-Lite    Vision Agent   Search Agent
          │            │            │
          ↓            ↓            ↓
     Classification  Grounding   Retrieval
          │            │            │
          └────────────┼────────────┘
                       ↓
                 Reasoning Layer
                       ↓
                 Decision Layer
                       ↓
              Human / System Action