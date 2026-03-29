<p align="center">
  <img src="https://img.shields.io/badge/Platform-ESP32-blue?style=for-the-badge&logo=espressif&logoColor=white" alt="ESP32"/>
  <img src="https://img.shields.io/badge/AI_Powered-Gemini_|_Claude-blueviolet?style=for-the-badge&logo=google&logoColor=white" alt="AI Powered"/>
  <img src="https://img.shields.io/badge/Toolchain-Arduino_CLI-teal?style=for-the-badge&logo=arduino&logoColor=white" alt="Arduino CLI"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
</p>

<h1 align="center">🤖 Microcontroller AI Agent Framework</h1>

<p align="center">
  <b>An open-source framework that lets AI agents write, compile, flash, and debug microcontroller code autonomously — while learning from every interaction.</b>
</p>

<p align="center">
  <i>Bridge the gap between probabilistic Large Language Models and deterministic embedded hardware.</i>
</p>

---

## 📖 Table of Contents

- [The Problem](#-the-problem)
- [The Solution](#-the-solution)
- [System Architecture](#-system-architecture)
- [Skills Evolution Engine](#-skills-evolution-engine)
- [Self-Annealing Loop](#-self-annealing-loop)
- [Project Structure](#-project-structure)
- [Included Projects](#-included-projects)
- [Getting Started](#-getting-started)
- [How It Works — End to End](#-how-it-works--end-to-end)
- [Execution Scripts](#-execution-scripts)
- [Hardware Reference](#-hardware-reference-esp32-devkitc-v4)
- [Adapting to Other Microcontrollers](#-adapting-to-other-microcontrollers)
- [Contributing](#-contributing)
- [License](#-license)

---

## ❓ The Problem

LLMs are **probabilistic**. Hardware is **deterministic**. When you ask an AI to "blink an LED on my ESP32," it might:

- ❌ Use the wrong GPIO pin for `LED_BUILTIN` (many ESP32 boards don't define it)
- ❌ Forget the voltage divider needed to protect a 3.3V ADC from a 5V sensor
- ❌ Hallucinate an Arduino library that doesn't exist
- ❌ Silently use SPI flash pins (D0–D3, CMD, CLK), bricking your code

**Compounding error math:** If an AI is 90% accurate at each step, over just 5 sequential steps the probability of an entirely correct outcome drops to **59%**. For hardware, a single wrong step can mean a fried component.

---

## 💡 The Solution

This framework introduces a **3-Layer Architecture** that isolates AI decision-making from deterministic execution, plus a **Skills Evolution Engine** that lets the AI build a persistent, verified knowledge base from every successful hardware interaction.

> **The AI never "forgets" how to wire your ZMPT101B sensor or which GPIO pin is safe. It writes it down and reads it back every time.**

---

## 🏗️ System Architecture

The framework is built on a strict separation of concerns across three layers:

```mermaid
graph TB
    subgraph "Layer 1 — DIRECTIVE"
        D1[📋 directives/ai_hardware_control.md]
        D2[📋 directives/template_directive.md]
    end
    
    subgraph "Layer 2 — ORCHESTRATION"
        AI[🧠 AI Agent<br/>Gemini / Claude / GPT]
    end
    
    subgraph "Layer 3 — EXECUTION"
        E1[🐍 execution/esp32_bridge.py]
        E2[📊 execution/plot_serial.py]
        E3[📈 execution/plot_realtime.py]
        E4[📉 execution/plot_current.py]
        CLI[⚙️ arduino-cli<br/>compile / upload / monitor]
    end

    subgraph "Knowledge Base"
        S1[📝 skills/blink_esp32_led.md]
        S2[📝 skills/ac_voltage_measurement.md]
        S3[📝 skills/wifi_web_server_led.md]
        S4[📝 skills/oscilloscope_system.md]
        S5[📝 skills/ac_current_measurement.md]
        HW[📸 ESP32/my_ESP32.png]
        DOCS[📖 ESP32/DOCS.md]
        REF[📖 arduino_cli_reference.md]
    end

    D1 --> AI
    D2 --> AI
    AI --> E1
    AI --> E2
    AI --> E3
    AI --> E4
    AI --> CLI
    S1 --> AI
    S2 --> AI
    S3 --> AI
    S4 --> AI
    S5 --> AI
    HW --> AI
    DOCS --> AI
    REF --> AI
    AI -->|learns & writes| S1
    CLI -->|flashes| MCU[🔌 ESP32 Hardware]
    E1 -->|HTTP| MCU
```

### Layer Details

| Layer | Role | Location | What It Does |
|:------|:-----|:---------|:-------------|
| **1. Directive** | *What to do* | `directives/` | Markdown SOPs defining goals, inputs, tools, outputs, and edge cases — like instructions for an employee |
| **2. Orchestration** | *Decision making* | The AI Agent | Reads directives, checks skills, invokes execution scripts in the right order, handles errors, and updates knowledge |
| **3. Execution** | *Doing the work* | `execution/` + `arduino-cli` | Deterministic Python scripts and CLI commands — reliable, testable, fast |

### Why This Works

```mermaid
graph LR
    A["Traditional AI<br/>5 steps × 90% accuracy"] -->|"= 59% success"| F1["❌ Unreliable"]
    B["This Framework<br/>AI decides + Scripts execute"] -->|"AI: routing only<br/>Scripts: 100% deterministic"| F2["✅ Reliable"]
```

By pushing complexity into deterministic scripts, the AI only needs to make high-level routing decisions — dramatically reducing the surface area for errors.

---

## 🧠 Skills Evolution Engine

The Skills system is the **core innovation** of this framework. Every time the AI successfully completes a hardware task, it writes a structured Markdown file into `skills/` documenting:

```mermaid
graph TD
    TASK["🎯 New Task<br/>'Measure AC Voltage'"] --> CHECK{"📂 Check skills/<br/>Does a skill exist?"}
    CHECK -->|Yes| READ["📖 Read existing skill<br/>ac_voltage_measurement.md"]
    CHECK -->|No| RESEARCH["🔬 Research from<br/>ESP32/DOCS.md + CLI ref"]
    READ --> EXECUTE["⚡ Execute with<br/>proven context"]
    RESEARCH --> EXECUTE
    EXECUTE --> SUCCESS{"✅ Success?"}
    SUCCESS -->|Yes| WRITE["📝 Write/Update Skill<br/>Pin, Code, Wiring, Gotchas"]
    SUCCESS -->|No| ANNEAL["🔄 Self-Anneal<br/>Fix → Test → Retry"]
    ANNEAL --> EXECUTE
    WRITE --> STRONGER["💪 System is now<br/>permanently stronger"]
```

### What a Skill File Contains

Each skill is a structured document that captures **everything** needed to reproduce a task:

| Section | Purpose | Example |
|:--------|:--------|:--------|
| **Hardware Connection** | Exact pins, ports, components | `GPIO 35 → 330Ω voltage divider → ZMPT101B OUT` |
| **Core Code** | Proven, tested code snippets | RMS calculation with `double` math to prevent overflow |
| **Calibration Constants** | Tuned values from real-world testing | `sensitivity = 1.77` calibrated against a multimeter |
| **Interlinking** | How this skill connects to others | "Reuse WiFi.h logic from `wifi_web_server_led.md`" |
| **Hallucination Stoppers** | Critical things the AI must NOT get wrong | "ALWAYS define `LED_BUILTIN 2` — the generic FQBN doesn't define it" |

### Current Skills Library

| Skill | File | Key Knowledge |
|:------|:-----|:--------------|
| 🔴 Blink Internal LED | `blink_esp32_led.md` | GPIO 2, `LED_BUILTIN` must be manually defined |
| 💡 Blink External LED | `blink_external_led.md` | GPIO 23, 220Ω resistor, polarity awareness |
| 🌐 WiFi Web Server | `wifi_web_server_led.md` | Dark-mode dashboard, AJAX, 2.4GHz only |
| ⚡ AC Voltage (ZMPT101B) | `ac_voltage_measurement.md` | GPIO 35, 330Ω/330Ω divider, custom RMS function |
| 🔌 AC Current (ACS712) | `ac_current_measurement.md` | GPIO 34, 1kΩ/1kΩ divider, Rob Tillaart library |
| 📊 Oscilloscope | `oscilloscope_system.md` | GPIO 27 (charge), GPIO 34 (measure), RC circuit |
| 🤖 AI Integrated Control | `ai_integrated_control.md` | Closed-loop: ESP32 ↔ Python Bridge ↔ AI Agent |

---

## 🔄 Self-Annealing Loop

When something breaks (and it will — hardware is unforgiving), the system doesn't just fail. It **learns**:

```mermaid
sequenceDiagram
    participant User
    participant AI as AI Agent
    participant Script as Execution Script
    participant HW as ESP32 Hardware

    User->>AI: "Measure AC Voltage"
    AI->>AI: Check skills/ for existing context
    AI->>Script: arduino-cli compile ACVoltageProject
    Script-->>AI: ❌ Compilation Error (LED_BUILTIN undefined)
    
    Note over AI: Self-Annealing Triggered
    AI->>AI: Read error → Fix code → Add #define
    AI->>Script: arduino-cli compile ACVoltageProject
    Script-->>AI: ✅ Compilation Success
    AI->>Script: arduino-cli upload -p /dev/ttyUSB0
    Script-->>HW: Flash firmware
    HW-->>Script: Serial output: "Voltage: 247.3V"
    AI->>AI: Update skills/ac_voltage_measurement.md
    AI-->>User: "Done! Reading 247.3V. Skill updated."
    
    Note over AI: System is now permanently stronger
```

**The 5-step annealing process:**
1. **Detect** — Read the error message and stack trace
2. **Diagnose** — Identify root cause (wrong pin? missing library? overflow?)
3. **Fix** — Modify the script or sketch
4. **Test** — Recompile and re-upload
5. **Learn** — Update the directive and/or skill file so the error never recurs

---

## 📂 Project Structure

```
microcontroller_agent/
│
├── 📋 gemini.md                    # Core system prompt — defines the 3-layer architecture
├── 📖 arduino_cli_reference.md     # Complete Arduino CLI command reference
├── 📖 microcontroller_agent_guide.md # Full replication guide
│
├── 📁 .agent/rules/               # AI behavioral rules
│   ├── ESP32_general.md            #   → Always check docs, CLI ref, board photo
│   └── skills_update.md            #   → Always write skills after completing tasks
│
├── 📁 directives/                  # Layer 1 — Standard Operating Procedures
│   ├── ai_hardware_control.md      #   → Autonomous sensor-based LED control
│   └── template_directive.md       #   → Template for creating new directives
│
├── 📁 execution/                   # Layer 3 — Deterministic Python scripts
│   ├── esp32_bridge.py             #   → HTTP bridge: AI ↔ ESP32 (get/ON/OFF)
│   ├── plot_serial.py              #   → Oscilloscope: serial → matplotlib graph
│   ├── plot_realtime.py            #   → Real-time live plotting
│   └── plot_current.py             #   → AC current waveform visualization
│
├── 📁 skills/                      # The AI's persistent hardware memory
│   ├── SKILL_TEMPLATE.md           #   → Template for new skills
│   ├── blink_esp32_led.md          #   → Internal LED blink (GPIO 2)
│   ├── blink_external_led.md       #   → External LED blink (GPIO 23)
│   ├── wifi_web_server_led.md      #   → WiFi dashboard control
│   ├── ac_voltage_measurement.md   #   → ZMPT101B precision measurement
│   ├── ac_current_measurement.md   #   → ACS712 current sensing
│   ├── oscilloscope_system.md      #   → Capacitor charge/discharge viz
│   └── ai_integrated_control.md    #   → Closed-loop AI control system
│
├── 📁 ESP32/                       # Hardware documentation
│   ├── DOCS.md                     #   → ESP32-DevKitC V4 full pinout & specs
│   ├── my_ESP32.png                #   → Photo of the actual user's board
│   └── general_esp32_diagram.png   #   → Generic pinout reference diagram
│
├── 📁 BlinkProject/                # ✅ Complete Arduino sketch
├── 📁 WifiWebServer/               # ✅ Complete Arduino sketch
├── 📁 ACVoltageProject/            # ✅ Complete Arduino sketch
├── 📁 ACCurrentProject/            # ✅ Complete Arduino sketch
└── 📁 OscilloscopeProject/         # ✅ Complete Arduino sketch
```

---

## 🔧 Included Projects

Each project was autonomously generated, compiled, uploaded, and debugged by the AI agent. They serve as both working examples and proof of the framework's capabilities.

### 1. 🔴 BlinkProject
> **Difficulty:** Beginner · **Pin:** GPIO 2 (internal LED)

The foundational "Hello World" of embedded systems. Validates the entire toolchain: IDE → Arduino CLI → ESP32.

**Key Learning:** The generic `esp32:esp32:esp32` FQBN does **not** define `LED_BUILTIN`. The AI discovered this, fixed it, and permanently recorded it in `skills/blink_esp32_led.md`.

---

### 2. 🌐 WifiWebServer
> **Difficulty:** Intermediate · **Pin:** GPIO 23 (LED) · **Protocol:** HTTP/WiFi

A premium dark-mode web dashboard with glassmorphism design, served directly from the ESP32. Toggle hardware over the local network using AJAX fetch calls — no page reload.

```mermaid
graph LR
    PHONE["📱 Phone/Browser"] -->|HTTP GET /H or /L| ESP["🔌 ESP32<br/>WiFiServer:80"]
    ESP -->|JSON response| PHONE
    ESP -->|digitalWrite| LED["💡 LED on GPIO 23"]
```

**Key Learning:** ESP32 only supports **2.4GHz WiFi**. The AI discovered connection failures with 5GHz and documented it in the skill.

---

### 3. ⚡ ACVoltageProject (ZMPT101B)
> **Difficulty:** Advanced · **Sensor Pin:** GPIO 35 · **Sensor:** ZMPT101B Voltage Transformer

Precision AC mains voltage measurement using a 3-stage pipeline:

```mermaid
graph LR
    AC["🔌 AC Mains<br/>~230V"] --> ZMPT["ZMPT101B<br/>Transformer"]
    ZMPT -->|"5V signal"| DIV["Voltage Divider<br/>330Ω / 330Ω"]
    DIV -->|"2.5V safe signal"| ADC["ESP32 ADC<br/>GPIO 35"]
    ADC -->|"12-bit raw"| RMS["Custom RMS<br/>Algorithm"]
    RMS -->|"Scaled"| OUT["📟 247.3V"]
```

**Key Learnings:**
- Standard libraries caused `uint32_t` overflow → Custom `double` math RMS function
- 5V sensor output clipped the 3.3V ADC → Solved with 50% voltage divider
- Calibration constant `1.77` tuned against a physical multimeter

---

### 4. 🔌 ACCurrentProject (ACS712)
> **Difficulty:** Advanced · **Sensor Pin:** GPIO 34 · **Sensor:** ACS712-05A Hall Effect

True RMS AC current measurement through the load (in series). Uses the Rob Tillaart `ACS712` library.

```mermaid
graph LR
    LIVE["⚡ Mains Live"] --> ACS["ACS712<br/>Hall Sensor"]
    ACS --> LOAD["💡 Load<br/>(Light Bulb)"]
    LOAD --> NEUTRAL["Mains Neutral"]
    ACS -->|"5V analog out"| DIV2["Voltage Divider<br/>1kΩ / 1kΩ"]
    DIV2 -->|"2.5V safe"| ADC2["ESP32 ADC<br/>GPIO 34"]
```

> ⚠️ **WARNING:** This project involves AC mains electricity. Never touch the high-voltage side while powered.

---

### 5. 📊 OscilloscopeProject
> **Difficulty:** Intermediate · **Charge Pin:** GPIO 27 · **Measure Pin:** GPIO 34

Turns the ESP32 into a basic oscilloscope to visualize capacitor charge/discharge curves. Data is streamed over serial and plotted in real-time using `execution/plot_serial.py` (matplotlib).

```mermaid
graph LR
    PIN27["GPIO 27<br/>(Charge Control)"] --> R["Resistor<br/>1kΩ–10kΩ"]
    R --> CAP["Capacitor<br/>100μF"]
    CAP --> GND["GND"]
    R -->|"Junction"| PIN34["GPIO 34<br/>(ADC Measure)"]
    PIN34 -->|"Serial 115200"| PC["🖥️ Python<br/>plot_serial.py"]
    PC --> GRAPH["📈 Exponential<br/>Charge Curve"]
```

**Key Learning:** Time constant τ = R × C. If the curve is too fast, increase R.

---

## 🚀 Getting Started

### Prerequisites

| Requirement | Purpose |
|:------------|:--------|
| **Agentic IDE** | An AI code editor (Windsurf, Cursor, or Antigravity) that can execute terminal commands |
| **Arduino CLI** | Installed and on PATH — [Installation Guide](https://arduino.github.io/arduino-cli/latest/installation/) |
| **Python 3.8+** | For execution scripts (`esp32_bridge.py`, `plot_serial.py`) |
| **ESP32 DevKit** | Connected via USB (or any supported microcontroller) |

### Step-by-Step Setup

```bash
# 1. Clone the repository
git clone https://github.com/MakadiyaHarsh/microcontroller_agent.git
cd microcontroller_agent

# 2. Install Arduino CLI (if not already installed)
curl -fsSL https://raw.githubusercontent.com/arduino/arduino-cli/master/install.sh | sh

# 3. Configure ESP32 board support
arduino-cli config init
arduino-cli config add board_manager.additional_urls \
  https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
arduino-cli core update-index
arduino-cli core install esp32:esp32

# 4. Install Python dependencies (for execution scripts)
pip install pyserial matplotlib requests

# 5. Verify your board is connected
arduino-cli board list
```

### First Run — Blink Test

Open the project in your agentic IDE and prompt the AI:

> *"Perform a simple blink test to verify my ESP32 connection."*

The AI will:
1. ✅ Read `ESP32/DOCS.md` and analyze `ESP32/my_ESP32.png` for your board layout
2. ✅ Check `arduino_cli_reference.md` for the correct compile/upload commands
3. ✅ Check `skills/blink_esp32_led.md` for known gotchas (like `LED_BUILTIN`)
4. ✅ Generate, compile, and flash the sketch
5. ✅ Update the skill file with any new learnings

---

## ⚙️ How It Works — End to End

Here's the complete flow when a user requests a new hardware task:

```mermaid
flowchart TD
    START["👤 User Request<br/>'Add AC voltage monitoring'"] --> RULES["📋 AI reads .agent/rules/<br/>ESP32_general.md + skills_update.md"]
    RULES --> SKILLS{"🔍 Check skills/<br/>Existing skill?"}
    
    SKILLS -->|"Found: ac_voltage_measurement.md"| LOAD["📖 Load proven context:<br/>GPIO 35, divider, RMS code"]
    SKILLS -->|"Not found"| DOCS["📖 Research from:<br/>ESP32/DOCS.md<br/>arduino_cli_reference.md<br/>ESP32/my_ESP32.png"]
    
    LOAD --> DIRECTIVE["📋 Check directives/<br/>for relevant SOP"]
    DOCS --> DIRECTIVE
    
    DIRECTIVE --> CODE["✍️ Generate .ino sketch"]
    CODE --> COMPILE["⚙️ arduino-cli compile<br/>--fqbn esp32:esp32:esp32da"]
    
    COMPILE -->|"❌ Error"| ANNEAL["🔄 Self-Anneal:<br/>Read error → Fix → Retry"]
    ANNEAL --> COMPILE
    
    COMPILE -->|"✅ Success"| UPLOAD["📤 arduino-cli upload<br/>-p /dev/ttyUSB0"]
    UPLOAD --> VERIFY["🔍 Verify via Serial Monitor<br/>or execution/esp32_bridge.py"]
    
    VERIFY -->|"❌ Wrong readings"| CALIBRATE["🎯 Calibrate:<br/>Adjust constants, re-test"]
    CALIBRATE --> CODE
    
    VERIFY -->|"✅ Working"| SKILL_WRITE["📝 Write/Update<br/>skills/ac_voltage_measurement.md"]
    SKILL_WRITE --> DONE["✅ Task Complete<br/>System permanently improved"]
```

---

## 🐍 Execution Scripts

These are the deterministic Layer 3 tools that the AI orchestrates:

| Script | Purpose | Usage |
|:-------|:--------|:------|
| `esp32_bridge.py` | HTTP bridge between AI and ESP32 | `python execution/esp32_bridge.py get\|ON\|OFF` |
| `plot_serial.py` | Capture serial data → generate oscilloscope graph | `python execution/plot_serial.py` |
| `plot_realtime.py` | Live real-time matplotlib plotting | `python execution/plot_realtime.py` |
| `plot_current.py` | AC current waveform visualization | `python execution/plot_current.py` |

### ESP32 Bridge Architecture

```mermaid
sequenceDiagram
    participant AI as 🧠 AI Agent
    participant Bridge as 🐍 esp32_bridge.py
    participant ESP as 🔌 ESP32 (WiFi)
    
    AI->>Bridge: python esp32_bridge.py get
    Bridge->>ESP: HTTP GET /json
    ESP-->>Bridge: {"led_status": "OFF", "light_level": 342}
    Bridge-->>AI: JSON response
    
    Note over AI: Reasoning: light_level < 500 → Turn ON
    
    AI->>Bridge: python esp32_bridge.py ON
    Bridge->>ESP: HTTP GET /H
    ESP-->>Bridge: 200 OK (LED toggled)
    Bridge-->>AI: "Successfully sent command: ON"
```

---

## 🔌 Hardware Reference: ESP32-DevKitC V4

### Pin Safety Guide

The AI uses this knowledge to avoid dangerous pin selections:

| Category | Pins | Notes |
|:---------|:-----|:------|
| ✅ **Safe GPIO (Output)** | 23, 22, 21, 19, 18, 5, 17, 16, 27, 26, 25 | General-purpose, no boot conflicts |
| ✅ **Safe ADC (Input-only)** | 34, 35, 36 (VP), 39 (VN) | ADC1 channels, input-only, no pull-up |
| ⚠️ **Strapping Pins** | 0, 2, 12, 15 | Affect boot behavior — use with caution |
| 🚫 **SPI Flash (Never Use)** | D0 (7), D1 (8), D2 (9), D3 (10), CMD (11), CLK (6) | Internal flash memory — will break your board |
| ⚠️ **Serial** | TX (1), RX (3) | Used for USB communication |

### Voltage Divider Pattern

Since ESP32 ADC is **3.3V max** but many sensors output **5V**, we use a voltage divider:

```
Sensor OUT (5V) ──── [R1] ──── Junction ──── [R2] ──── GND
                                  │
                            ESP32 GPIO (safe 2.5V)
```

| Project | R1 | R2 | Scale Factor |
|:--------|:---|:---|:-------------|
| AC Voltage (ZMPT101B) | 330Ω | 330Ω | 50% |
| AC Current (ACS712) | 1kΩ | 1kΩ | 50% |

---

## 🔄 Adapting to Other Microcontrollers

This framework is **not ESP32-specific**. The hardware layer is fully swappable:

```mermaid
graph TD
    subgraph "Swap These"
        H1["ESP32/DOCS.md → YOUR_MCU/DOCS.md"]
        H2["ESP32/my_ESP32.png → YOUR_MCU/my_board.png"]
        H3[".agent/rules/ → Update references"]
        H4["arduino_cli_reference.md → Update FQBN"]
    end
    
    subgraph "Keep These"
        K1["gemini.md — 3-Layer Architecture"]
        K2["directives/ — SOP Framework"]
        K3["execution/ — Python Scripts"]
        K4["skills/ — Will rebuild automatically"]
    end
```

### Quick Migration Steps

| Step | Action | Example |
|:-----|:-------|:--------|
| 1 | Replace hardware docs | Copy your MCU datasheet into `YOUR_MCU/DOCS.md` |
| 2 | Add a board photo | Take a photo → `YOUR_MCU/my_board.png` |
| 3 | Update AI rules | Change `@ESP32/docs.md` → `@YOUR_MCU/DOCS.md` in `.agent/rules/` |
| 4 | Update CLI reference | Change FQBN from `esp32:esp32:esp32da` to your board's FQBN |
| 5 | Run first task | Ask: *"Blink an LED to verify connection"* — the skills system bootstraps itself |

**Tested/Compatible Platforms:**
- ✅ ESP32 (Primary)
- 🔄 Arduino Uno / Nano (via `arduino:avr:uno`)
- 🔄 STM32 (via STM32duino core)
- 🔄 Raspberry Pi Pico (via `rp2040:rp2040:rpipico`)

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Add Hardware Templates** — Migrate the framework to a new microcontroller and submit a PR with the new `Hardware/` folder
2. **Add Skills** — Successfully complete a new sensor integration and contribute the skill file
3. **Add Execution Scripts** — Write new deterministic tools for the `execution/` layer
4. **Improve Directives** — Create new SOPs for common embedded tasks

### Contribution Workflow

```bash
# Fork and clone
git clone https://github.com/MakadiyaHarsh/microcontroller-agent.git

# Create a feature branch
git checkout -b feature/stm32-support

# Make your changes, then submit a PR
git push origin feature/stm32-support
```

---

## 📝 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <b>Built with the philosophy:</b><br/>
  <i>"Treat the microcontroller not just as hardware, but as a living environment that the AI understands through documentation and continuous learning."</i>
</p>

<p align="center">
  Made with 🧠 + 🔌 by <a href="https://github.com/MakadiyaHarsh">Harsh</a>
</p>
