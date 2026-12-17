# 🔄 Automated Turntable Sorting System (CODESYS + Factory I/O)

![PLC](https://img.shields.io/badge/PLC-CODESYS%20V3.5%20(Soft--PLC)-005EB8?style=for-the-badge)
![Simulation](https://img.shields.io/badge/3D%20Simulation-Factory%20I%2FO-0091DC?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Protocol-OPC%20UA%20(Port%204840)-F57C00?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-IEC%2061131--3%20Ladder%20Logic-2E7D32?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Finite%20State%20Machine-1E3A8A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**Tags:** `codesys` • `factory-io` • `opc-ua` • `plc-programming` • `ladder-logic` • `state-machine` • `turntable-sorting` • `virtual-commissioning` • `industrial-automation`

An industrial automation **Virtual Commissioning** project implementing an **Automated Turntable Sorting System** using **CODESYS V3** (`PLC_PRG` Ladder Diagram & `GVL`) connected to **Factory I/O** via **OPC UA (`opc.tcp://localhost:4840`)**. The system sorts incoming boxes by height (**High Box** vs. **Low Box**) using a clean **Integer Step Finite State Machine (`GVL.InState : INT`)**.

---

## 🎯 Key Engineering Features

* **Integer Step Finite State Machine (`GVL.InState : INT`):** Structures the entire control sequence into distinct numeric states (`0`, `10`, `20`, `30`, `40`, `50`), ensuring modular logic, easy debugging, and zero double-coil conflicts.
* **Direct OPC UA Integration:** Communicates natively between **CODESYS Control Win V3** (OPC UA Server) and **Factory I/O** (OPC UA Client) on `opc.tcp://localhost:4840` without requiring external middleware.
* **Height Classification & Latching Memory:** Differentiates **High Boxes** (`HighBox` + `LowBox`) and **Low Boxes** (`LowBox` + `NOT HighBox`) during loading, storing the result in internal flags (`HighState` / `LowState`) until unloading completes.
* **Edge-Triggered Transitions:** Uses rising-edge (`P`) and falling-edge (`N`) contacts for sensor triggers (`AtEntry`, `AtFront`, `AtUnloadPosition`, `AtLeftExit`, `AtRightExit`) to guarantee deterministic state stepping.
* **Continuous Looping & Master Stop:** Automatically resets back to `State 10` after each box clears the exit sensors and stops safely via the normally closed `Stop` interlock.

---

## 🧩 System Architecture

```text
+-----------------------------------+        OPC UA (TCP)         +-----------------------------------+
|            CODESYS V3             | <-------------------------> |            Factory I/O            |
|  - Soft-PLC (PLC_PRG Ladder LD)   |   opc.tcp://localhost:4840  |  - Turntable Sorting 3D Scene     |
|  - Global Variable List (GVL)     |   21 Mapped Tags (BOOL/INT) |  - Sensors (Entry/Front/Exit/Box) |
|  - FSM Logic (InState : INT)      |                             |  - Actuators (Conveyors/Turn/Load)|
+-----------------------------------+                             +-----------------------------------+
```

---

## 🔌 Factory I/O ↔ CODESYS (`GVL`) OPC UA Mapping

**OPC UA Server Endpoint:** `opc.tcp://localhost:4840`

| Factory I/O Tag | Direction | CODESYS Variable (`GVL`) | Data Type | Function Description |
| :--- | :---: | :--- | :---: | :--- |
| `At entry` | Input → PLC | `GVL.AtEntry` | `BOOL` | Detects incoming box entering the feeder conveyor |
| `At front` | Input → PLC | `GVL.AtFront` | `BOOL` | Detects box arriving at the front/center of the turntable |
| `At unload position` | Input → PLC | `GVL.AtUnloadPosition` | `BOOL` | Confirms turntable has rotated to the unload position |
| `At left exit` | Input → PLC | `GVL.AtLeftExit` | `BOOL` | Detects box exiting through the left conveyor path |
| `At right exit` | Input → PLC | `GVL.AtRightExit` | `BOOL` | Detects box exiting through the right conveyor path |
| `High box` | Input → PLC | `GVL.HighBox` | `BOOL` | Height sensor detecting tall boxes |
| `Low box` | Input → PLC | `GVL.LowBox` | `BOOL` | Height sensor detecting short boxes |
| `Start` | Input → PLC | `GVL.Start` | `BOOL` | System Start push button (NO) |
| `Stop` | Input → PLC | `GVL.Stop` | `BOOL` | System Stop push button (NC / Master Reset) |
| `Emitter 1 (Emit)` | PLC → Output | `GVL.Emitter` | `BOOL` | Spawns a new box onto the entry conveyor |
| `Entry conveyor` | PLC → Output | `GVL.EntryConv` | `BOOL` | Drives the entry conveyor continuously when `StateON` |
| `Feeder conveyor` | PLC → Output | `GVL.FeederConveyor` | `BOOL` | Drives the feeder conveyor continuously when `StateON` |
| `Left conveyor` | PLC → Output | `GVL.LeftConv` | `BOOL` | Drives the left exit conveyor continuously when `StateON` |
| `Right conveyor` | PLC → Output | `GVL.RightConv` | `BOOL` | Drives the right exit conveyor continuously when `StateON` |
| `Load` | PLC → Output | `GVL.Load` | `BOOL` | Loads box onto turntable (`State 20`) & unloads high box (`State 40`) |
| `Turn` | PLC → Output | `GVL.Turn` | `BOOL` | Rotates and holds the turntable (`State 30`, `40`, `50`) |
| `Unload` | PLC → Output | `GVL.Unload` | `BOOL` | Pushes low box off the turntable (`State 50`) |
| *(Internal)* | Internal | `GVL.StateON` | `BOOL` | Latched system active status flag |
| *(Internal)* | Internal | `GVL.InState` | `INT` | Active Finite State Machine step number |
| *(Internal)* | Internal | `GVL.HighState` | `BOOL` | Latched memory flag for High Box classification |
| *(Internal)* | Internal | `GVL.LowState` | `BOOL` | Latched memory flag for Low Box classification |

---

## 📊 State Machine Workflow

![State Diagram](docs/state_diagram.png)

| State (`GVL.InState`) | Stage Name | Active Actions & Outputs | Transition Condition |
| :---: | :--- | :--- | :--- |
| **`0`** | **OFF / Idle** | All actuators OFF, `StateON = FALSE` | `Start` (`P`) → `State 10` |
| **`10`** | **Feeding** | `Emitter` ON, reset `HighState` & `LowState`, `Load`/`Unload`/`Turn` OFF | `AtEntry` (`P`) → `State 20` |
| **`20`** | **Load & Sensoring** | `Emitter` OFF, `Load` ON, classify `HighBox` / `LowBox` | `AtFront` (`P`) → `State 30` |
| **`30`** | **Turning** | `Load` OFF, `Turn` ON | `AtUnloadPosition` (`P`) + `HighState` → `State 40`<br>`AtUnloadPosition` (`P`) + `LowState` → `State 50` |
| **`40`** | **Unload High Box** | `Load` ON, `Turn` held ON | `AtLeftExit` (`N`) OR `AtRightExit` (`N`) → `State 10` |
| **`50`** | **Unload Low Box** | `Unload` ON, `Turn` held ON | `AtLeftExit` (`N`) OR `AtRightExit` (`N`) → `State 10` |

> **Master Stop:** Pressing `GVL.Stop` at any time resets `GVL.InState` to `0` and resets `GVL.StateON` to `FALSE`.

---

## 💻 CODESYS Ladder Logic (`PLC_PRG` — 14 Rungs)

The program is divided into two structured blocks:
* **Step Transition Block (Rungs 1–7):** Manages `GVL.InState` transitions from `Start`, `Stop`, edge-triggered sensors, height-based branching, and exit looping.
* **Actuator & Classification Block (Rungs 8–14):** Drives conveyors (`StateON`), resets previous memory & fires `Emitter`, latches `HighState`/`LowState`, and controls `Load`, `Turn`, and `Unload` using `OR` and `EQ` function blocks.

### Rungs 1–5: Master Stop, Start, Entry, Front & High-Box Branch
![Ladder Diagram Rung 1-5](docs/ladder_p1_clean.png)

### Rungs 6–10: Low-Box Branch, Exit Loop, Conveyors, Emitter & High Classification
![Ladder Diagram Rung 6-10](docs/ladder_p3_clean.png)

### Rungs 11–14: Low Classification, Load, Turn & Unload Control
![Ladder Diagram Rung 11-14](docs/ladder_p5_clean.png)

---

## 🚀 How to Run the Simulation

1. **CODESYS V3:** Open the project in `codesys_project/Testing_1.project`, ensure **CODESYS Control Win V3** is running, confirm **Symbol Configuration** exposes `GVL`, then **Login (`Alt + F8`)** and **Start (`F5`)**.
2. **Factory I/O:** Open the turntable sorting scene, navigate to **File → Drivers → OPC Client DA/UA**, enter the server endpoint `opc.tcp://localhost:4840`, map all tags according to the table above, and press **Play**.
3. **Operation:** Press the **Start** button to begin continuous automated sorting.

---

## 📁 Repository Structure

```text
codesys-factoryio-turntable-sorting/
├── README.md
├── LICENSE
├── codesys_project/
│   ├── Testing_1.project
│   ├── Ladder.pdf
│   └── GVL.pdf
└── docs/
    ├── factoryio_opcua_mapping.png
    ├── state_diagram.png
    ├── ladder_p1_clean.png
    ├── ladder_p3_clean.png
    ├── ladder_p5_clean.png
    └── Portofolio_Sistem_Meja_Putar_Otomatis_CODESYS.pdf
```

---

## 👤 Author

**Tegar Bayu Segara** — S1 Electrical Engineering, Universitas Sebelas Maret  
Focus: Industrial Automation, PLC/HMI Programming, & Virtual Commissioning

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
