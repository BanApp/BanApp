# Minjun Jung

**Embedded Systems & Silicon Validation Engineer**

*From register-level behavior to system-level reliability.*

`C/C++` · `ARM` · `RTOS` · `SoC` · `Hardware / Software Debugging`

```text
minjun@systems:~$ cat engineering.conf
[architecture]  ARM · multicore
[runtime]       RTOS · QNX · Classic AUTOSAR
[low_level]     device drivers · PMIC · watchdog · I2C
[concurrency]   scheduling · shared memory · cache coherency
[connectivity]  CAN FD · Ethernet · UDS · DoIP
[debugging]     TRACE32 · CANoe · Python · Jenkins
```

I build and debug low-level software for embedded systems, bridging hardware behavior, real-time execution, and reproducible validation.

[LinkedIn](https://www.linkedin.com/in/minjun-jung-21339b233) · [GitHub](https://github.com/BanApp)

---

## Experience

| Organization | Role | Period |
| :--- | :--- | :--- |
| **Tesla** | SI HW Engineer · Silicon Validation | Jan 2027 |
| **HL Klemove** | Platform Software Engineer | Feb 2024 – Dec 2026 |

## System stack

```mermaid
flowchart TB
    A["Diagnostics and application software"] --- B["Real-time execution / RTOS / QNX"]
    B --- C["Multicore scheduling / IPC / device drivers"]
    C --- D["ARM / MCU / SoC / peripherals"]
    V["Validation and debug"] -. "test and trace" .-> A
    V -.-> C
    V -.-> D
```

The diagram illustrates my engineering focus across the hardware/software boundary, rather than a specific product architecture.

## Engineering notes

### `01` Multicore real-time platform software
Designed and debugged software for multicore embedded systems, addressing task scheduling, execution-time constraints, synchronization, and cross-core communication. Investigated system-level timing failures and improved the reliability of real-time execution.

### `02` Hardware control and safety mechanisms
Developed and debugged low-level software for power-management devices, external watchdogs, reset sequences, and I2C communication. Investigated startup and recovery failures across hardware and software boundaries.

### `03` Shared-memory communication and system debugging
Implemented and investigated interprocessor communication, data integrity checks, timeout handling, and cache coherency. Used hardware-assisted debugging to identify failures in multicore systems and isolate their root causes.

### `04` Diagnostic and network software
Developed and integrated diagnostic communication software for embedded platforms, including UDS and DoIP functionality, transport interfaces, and bootloader integration. Participated in system-level integration and production issue resolution.

### `05` Automated platform validation
Developed Python-based validation tools and integrated regression workflows with Jenkins to reduce repetitive testing and strengthen coverage. Worked on test design, automated execution, failure analysis, and reproducibility.

> Professional work is summarized at a high level. Proprietary source code, internal specifications, and confidential project artifacts are not published.

## Public projects / labs

| Project | Focus |
| :--- | :--- |
| [BeMyPlant — Arduino](https://github.com/BanApp/BeMyPlant_Arduino) | Embedded device programming in C++ |
| [ARGOS](https://github.com/BanApp/ARGOS) | Kubernetes network telemetry and anomaly detection |
| [Comic Translation Studio](https://github.com/BanApp/ComicTranslator) | Local-first OCR, computer vision, and automated quality checks |

## Awards & recognition

- **1st Place** — Smart Building Big Data Analysis Competition, 2023 ([project](https://github.com/BanApp/SmartBuilding-BigData-Competition))
- **2nd Place** — SKT × Hana Financial Group TECH4GOOD Hackathon, 2023
- **3rd Place** — SKT FLY AI Challenger, 2023 ([project](https://github.com/BanApp/A.Dance_Backend))
- **1st Place** — K-IUM Medical AI Competition, 2022 ([project](https://github.com/BanApp/2022_K-Ium_AI_Competition))
- **3rd Place** — Smart City Ideathon, AI Services, 2022 ([project](https://github.com/BanApp/2022_SmartCity_Ideathon_AI))

B.S. in Computer Engineering · Dankook University
