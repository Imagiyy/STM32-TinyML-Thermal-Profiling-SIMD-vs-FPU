# 🔥 ThermoGuard — TinyML Thermal Profiling & Benchmark Dashboard

Bare-metal C **dual-horizon (`+3s` & `+10s`) TinyML thermal profiling** and 6-mode FP32/Int32/Int16 quantization benchmark on **STM32 Nucleo-64 (`F401RE`)**, paired with a live **FastAPI + Chart.js** telemetry dashboard.

[![MCU](https://img.shields.io/badge/MCU-STM32F401RE%20(Cortex--M4)-03234B?style=for-the-badge&logo=stmicroelectronics)](main.c)
[![Latency](https://img.shields.io/badge/SIMD%20Latency-56%20%C2%B5s%20(2.9x%20vs%20FPU)-15803d?style=for-the-badge)](#6-mode-quantization-benchmark)
[![Server](https://img.shields.io/badge/Dashboard-FastAPI%20%2B%20WebSocket-2563eb?style=for-the-badge&logo=fastapi)](backend/server.py)
[![License](https://img.shields.io/badge/License-MIT-475569?style=for-the-badge)](#license--contact)

![Dual-Horizon TinyML Benchmark Results](New_models/experiment_results_new.png)

---

## ⚡ Quickstart

Prerequisites: **Python 3.8+** (`pip`).

```bash
git clone https://github.com/Imagiyy/STM32-TinyML-Thermal-Profiling-SIMD-vs-FPU.git
cd STM32-TinyML-Thermal-Profiling-SIMD-vs-FPU

pip install -r requirements.txt
pip install -r ml_model/requirements.txt

# Launch FastAPI WebSocket telemetry server & open http://localhost:8000
uvicorn backend.server:app --host 0.0.0.0 --port 8000 --reload
```

- **With Physical Hardware:** Plug in your STM32 Nucleo-F401RE, pick `/dev/ttyACM0` (or `COM3`) at `115200` baud in the top bar, and click **Connect**. *(Linux permission fix: `sudo usermod -a -G dialout $USER`)*
- **Virtual Simulation (No Hardware Needed):** Select **`VIRTUAL_STM32`** from the port dropdown to stream 11-field simulated thermal transients at `500 ms` intervals.

---

## 🔌 System Overview & Pinout (`STM32F401RE` @ `16 MHz`)

```mermaid
flowchart LR
    Sensors["INA219 (I2C1) + ADC1<br/>MAX31855 (SPI1) + BME280"] --> MCU["STM32F401RE<br/>Dual-Head MLP / Newton Cooling"]
    MCU -->|"PA8 Gate"| FET["MOSFET Thermal<br/>Power Cutoff"]
    MCU -->|"USART2 115200"| API["FastAPI WebSocket<br/>& Chart.js (:8000)"]
```

![ThermoGuard Hardware Testbed Setup](docs/hardware_setup.png)

| STM32 Pin | Peripheral / Bus | Connected Hardware | Purpose |
| :--- | :--- | :--- | :--- |
| `PB8` / `PB9` | `I2C1` (SCL / SDA, `AF4`) | `INA219` (`0x40`), `BME280` (`0x76`/`0x77`) | `V_in`, current (`100 mΩ` shunt) & ambient temperature |
| `PA4` / `PA5` / `PA6` | `SPI1` (CS / SCK / MISO) | `MAX31855` Thermocouple ADC | Live KA7808 heatsink temperature |
| `PA0` | `ADC1` (`16x` oversample) | `20 kΩ / 10 kΩ` Voltage Divider | Regulated output voltage (`V_out`) |
| `PA8` *(D7)* | `GPIOA` Output | High-side MOSFET Gate | Thermal shutdown cutoff (`ON = 1`, active high) |
| `PA2` / `PA3` | `USART2` (`AF7`, `115200` baud) | ST-Link Virtual COM Port | Streams ASCII telemetry & DWT latencies |

> ⚠️ **Safety Cutoff Limits:** Firmware automatically trips `PA8` power cutoff when measured temperature reaches `THERMAL_SHUTDOWN_THRESHOLD = 8000` (`80.0 °C`) and reconnects below `70.0 °C` hysteresis (`main.c`). Monitor physical heatsink dissipation continuously during sustained KA7808 load runs.

---

## 🔬 6-Mode Quantization Benchmark

Measured directly on **STM32F401RE** via ARM DWT `CYCCNT` (`0` Flash wait states @ `16 MHz`) alongside holdout test accuracy:

| Mode | Arithmetic Mechanism | Measured Latency | Theor. Cycles | Holdout RMSE (3s / 10s) | Tracking Error (3s / 10s) |
| :---: | :--- | :---: | :---: | :---: | :---: |
| **Baseline** | Software FP32 (`__aeabi_f*`) | `251 µs` | `3,904` | `0.35°C / 0.85°C` | `0.35°C / 0.82°C` |
| **Mode 1** | Int32 (software division) | `230 µs` | `3,552` | `0.23°C / 0.61°C` | `0.15°C / 0.26°C` |
| **Mode 2** | Int32 (PoT shifts `>> 15`) | `170 µs` | `2,624` | `0.26°C / 0.62°C` | `0.15°C / 0.31°C` |
| **Mode 0** | Hardware FPU (`FP32`) | `162 µs` | `2,480` | `0.30°C / 0.93°C` | `0.18°C / 0.40°C` |
| **Mode 4** | Int16 (software division) | `135 µs` | `2,056` | `0.32°C / 0.76°C` | `0.23°C / 0.51°C` |
| **Mode 5** | **Int16 PoT + ARM `SMLAD` SIMD** | **`56 µs`** | **`848`** | **`0.10°C / 0.16°C`** | **`0.11°C / 0.23°C`** |

Mode 5 runs **2.9× faster than Hardware FPU (`56 µs` vs `162 µs`)** while achieving the lowest forecasting error.

<details>
<summary>🛠️ Retraining scripts, telemetry frame protocol, training plot &amp; project layout</summary>

### Retrain Dual-Horizon MLP & Regenerate 6 C Modes
```bash
python New_models/experiment_mlp_new.py
python New_models/build_6modes_new.py
```

### UART Telemetry Frame (`500 ms` cadence)
`timestamp_ms, V_in, V_out, I_mA, P_mW, T_ambient, T_measured, T_predicted_3s, T_predicted_10s, infer_us, fault_code` *(note `main.c` firmware defaults to `10` fields unless configured)*.

![ML Training Report](ml_model/training_report.png)

### Repository Structure
```text
.
├── main.c                  # Bare-metal CMSIS STM32F401RE firmware & DWT profiler
├── backend/server.py       # FastAPI server, serial reader & VIRTUAL_STM32 stream
├── frontend/               # Chart.js 4-line dashboard & CSV exporter
├── New_models/             # Dual-horizon MLP trainer & 6-mode C generator
├── ml_model/               # Original single-head baseline model (preserved)
├── dataset/                # Experimental thermal CSV captures (10Ω, 20Ω, noload, zero)
└── docs/
    ├── LATENCY_DERIVATION.md  # Full cycle-by-cycle ARM Cortex-M4 derivation
    └── hardware_setup.png     # Labeled STM32F401RE & KA7808 hardware testbed photo
```

</details>

> 📖 **Theoretical Derivation:** For the complete Phase A–D cycle-by-cycle instruction count derivation (`556–848` cycles) matching hardware DWT timings within `~5%`, see [`docs/LATENCY_DERIVATION.md`](docs/LATENCY_DERIVATION.md).

---

## 📄 License & Contact

Released under the **MIT License**.

- **Issues & Support:** [GitHub Issues](https://github.com/Imagiyy/STM32-TinyML-Thermal-Profiling-SIMD-vs-FPU/issues)
- **Direct Contact:** [zuwiabrar@gmail.com](mailto:zuwiabrar@gmail.com)
