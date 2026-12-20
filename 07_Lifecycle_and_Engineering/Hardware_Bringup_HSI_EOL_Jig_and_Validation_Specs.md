# Hardware Bring-Up Procedure, Tentative HSI Test Checklist, EOL Jig Specs & Final Validation Plan

> **Location:** `SSM-Planning/01_Master_Architecture_and_Governance/`
> **Companion Docs:** [Unified Deliverables Blueprint](SSM_Unified_ENGG_Deliverables_Blueprint.md) | [HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx](../Reference/Supporting_Files/02_Backend_and_API_Contracts/HLPL_Auto_Draft_Deliverables_Content_Matrix_v2.xlsx) (`DEL-01`–`DEL-07`)
> **SOP Alignment:** `SOP_HLPL_QMSP_HW_001.docx` (`HW_28` HSI, `HW_29` Basic Test Code, `HW_31`–`HW_35` Validation & Delivery)

---

## End-to-End Hardware Test & Validation Flow

```mermaid
flowchart LR
    A["1. Board Bring-Up<br/>(EHW: Unpowered -> Rails -> Clock -> SWD)"] --> B["2. HSI + Tentative HW Checklist<br/>(EHW -> FW: Raw Pins + Quick Test Methods)"]
    B --> C["3. Basic Test Code Ready<br/>(FW: CLI/AT/Binary Test Firmware)"]
    C --> D["4. EOL Test Specs & Jig Build<br/>(EOL/EMF: Pogo Fixture + Automated Flow)"]
    C --> E["5. Final Validation Plan Checklist<br/>(EHW + FW + QA: DVR, Func, Pilot, EOL)"]
```

---

## Part 1 — Device Bring-Up Procedure (`EHW` Bench Bring-Up)

*Executed on the first PCBA samples (`HW_30` / `HW_31`) before loading full application firmware.*

| Step | Check / Action | Method & Tool | Pass / Stop Condition | Safety / Notes |
| :---: | :--- | :--- | :--- | :--- |
| **1.1** | **Visual & Mechanical Inspection** | Microscope / Magnifier | No solder bridges, tombstones, reversed diodes/ICs, or missing critical BOM parts | Compare against `DEL-09` BOM & Assembly Drawing |
| **1.2** | **Unpowered Continuity & Short Check** | Multimeter (Ohms / Diode mode) | No dead short (`< 5 Ω`) between `VBAT`/`VIN`, `5V`, `3V3`, `1V8`, `VCC_RF` and `GND` | **STOP** if any rail is shorted; isolate via thermal cam / current injection |
| **1.3** | **Current-Limited First Power-Up** | Bench PSU (`CC` mode: `100 mA`–`250 mA` limit) | No smoke, no thermal spike (`< 50 °C` idle), PSU stays in `CV` mode | Use `12V`/`24V` nominal only after `5V` pre-check if buck allows |
| **1.4** | **Power Rail & Ripple Verification** | DMM + Oscilloscope (`AC` coupled, `20 MHz` BW) | All rails within `±3%`–`±5%` (e.g., `3.30V ±0.10V`), ripple `< 50 mVpp` | Check LDO/Buck enable & `PGOOD` sequence |
| **1.5** | **Reset, Boot Pins & Clocks** | Oscilloscope / Logic Analyzer | `NRST` clean high after RC delay; HSE/LSE crystals (`8/16/24/32.768 kHz`) oscillating | Verify `BOOT0`/`BOOT1` strap levels |
| **1.6** | **Debugger & Console Link** | SWD/JTAG (`ST-Link`/`J-Link`) + USB-UART | MCU IDCODE detected; flash erase/program succeeds; UART boot banner readable | Confirms `FW` can flash & debug (`Gate 1` ready) |
| **1.7** | **Protection & Reverse Polarity** | Bench PSU + Load | Reverse polarity / TVS / OVP / Fuse trips safely without board damage | Test on dedicated sacrifice/validation unit if destructive |

---

## Part 2 — HSI + Tentative Drafted Hardware Test Checklist (Before Test Code Ready)

> **Purpose:** `FW` already has raw-level hardware details in **HSI (`DEL-02`)** (exact MCU pins, ADC channels, scaling factors, I2C/SPI addresses, UART baud rates). This **tentative checklist** is handed over *alongside HSI before test code exists*, giving `FW` **every hardware criticality perspective** and the **fastest, easiest quick-test method** so `FW` can write `HW_29` Basic Testing Code quickly without guessing.

### How `FW` Should Implement Quick HW Test Mode (`HW_29` Best Practice)
- **Single Serial / USB-CDC Test CLI (or AT-style commands):** e.g., `TEST?`, `TEST:RAIL`, `TEST:IO`, `TEST:CAN`, `TEST:MODEM`, `TEST:GNSS`, `TEST:MEM`, `TEST:SLEEP`.
- **Raw + Scaled Dump:** Print both raw ADC counts (`0–4095`) and HSI-scaled engineering units (`mV`, `°C`) so `EHW` can immediately verify resistor dividers and op-amp gains.
- **Self-Contained Loopback / Echo:** Avoid needing external servers for basic HW check; use local loopback or deterministic LED/buzzer/JSON-line output (`PASS`/`FAIL` + measured value).

### Tentative Hardware Criticality Checklist (HSI → Basic Test Code)

| Test ID | Subsystem / Criticality | Raw HSI Reference | Easiest Quick-Test Method (For `FW` Test Code) | What `EHW` / `FW` Verifies |
| :--- | :--- | :--- | :--- | :--- |
| **T-01** | **MCU Identity & Clocks** | MCU Part, HSE/LSE pins | Print `UID`, `FW_TEST_VER`, SysClock freq & LSE lock status on boot | Confirms crystal accuracy & RTC tick |
| **T-02** | **Power & Battery ADC** | `VBAT_ADC`, `VINT_ADC`, `IGN_IN` + divider ratio | Sample 10x avg every 500 ms; print `raw_adc` + `mV` | Verifies ADC reference (`VREF+`), divider math & ignition detect |
| **T-03** | **Digital Inputs (`DIN`)** | `DIN1..N` active high/low, pull-up/down | Poll & print bitmask on change (or `TEST:DIN` command) | Verifies optocouplers/level-shifters & debounce |
| **T-04** | **Digital Outputs (`DOUT`/Relay/LED)** | `DOUT1..N`, `LED_R/G/B`, `BUZZER` | Toggle sequence (`1s ON / 1s OFF`) or `TEST:DOUT <ch> <0|1>` | Verifies MOSFET/driver sink/source & LED polarity |
| **T-05** | **CAN / RS485 / LIN Bus** | `CAN_TX/RX`, `EN/STB`, `RS485_DE` | Send 11-bit/29-bit frame (`0x123`) every 500 ms; echo received frames | Verifies transceiver `STB`/`DE` control & `120 Ω` termination |
| **T-06** | **Cellular Modem (4G/LTE/2G)** | `MODEM_PWRKEY`, `RESET`, `UART_AT`, `SIM_DET` | Power-on sequence -> send `AT`, `AT+CPIN?`, `AT+CSQ`, `AT+CGSN` (IMEI) | Confirms power-up timing, SIM detect & RF antenna path |
| **T-07** | **GNSS Receiver** | `GNSS_EN`, `UART_NMEA`, `1PPS` | Enable power -> stream/parse `$GNGGA`/`$GNRMC` -> print sat count & fix | Confirms LNA bias/active antenna & UART baud |
| **T-08** | **IMU / Accelerometer / Sensors** | `I2C/SPI` bus, `WHO_AM_I` addr, `INT1/2` | Read `WHO_AM_I` register + print `X/Y/Z` raw mg + temp | Confirms I2C pull-ups, address & orientation |
| **T-09** | **External Flash / EEPROM / SD** | `SPI/QSPI` CS, Flash ID | Read JEDEC ID -> Write/Read/Verify 1 test page (`0xAA55`) | Confirms memory wiring & SPI clock phase |
| **T-10** | **BLE / Wi-Fi (if fitted)** | `RF_EN`, `UART/SPI` | Scan/Advertise 1 beacon with device MAC/UID | Confirms RF match & MAC readability |
| **T-11** | **Low-Power / Sleep Current** | `STOP`/`STANDBY` wake pins (`IGN`, `RTC`, `IMU`) | `TEST:SLEEP <sec>` shuts down peripherals & enters deep sleep | `EHW` measures sleep current (`µA`/`mA`) with PPK2/DMM |

---

## Part 3 — EOL Test Specs Sheet (To Build Production Jig & Automated Flow)

*Owned by `EOL` / `EMF` Engineering using verified inputs from `EHW` (`DEL-05` Jig Pkg) & `FW` (`HW_29`/`HW_33`).*

### A. EOL Test Jig Hardware Specification
- **Mechanical Fixture:** Bed-of-nails pogo-pin clamp (spring-loaded gold-plated pogo pins) contacting `VBAT`, `GND`, `SWD` (`SWDIO`/`SWCLK`/`NRST`), `UART_TEST`, `CAN_H/L`, `RS485_A/B`, `IGN`, `DIN`/`DOUT` test pads, plus RF coupler/SMA port if conducted RF check is required.
- **Power & Current Measurement:** Programmable DC PSU (`12V`/`24V`) + inline precision current shunt / INA226 / PPK2 to measure **Inrush**, **Idle**, **Active TX**, and **Sleep** currents automatically.
- **Bus & Load Simulators:** USB-to-CAN analyzer, USB-to-RS485, programmable digital load/pull-up bank for `DIN`/`DOUT`, and barcode/QR scanner for PCB Serial / IMEI pairing.
- **Safety Interlocks:** Lid-closed micro-switch (power disabled when jig lid open), hardware over-current trip (`2A` fast cutoff), ESD-safe mat & grounding strap.

### B. Automated EOL Station Test Flow (`EOL-01` – `EOL-08`)

```mermaid
flowchart LR
    E1["1. Scan PCB QR<br/>& Clamp in Jig"] --> E2["2. Short & Power<br/>Check (Idle mA)"]
    E2 --> E3["3. Flash Test FW<br/>(SWD + Checksum)"]
    E3 --> E4["4. Run Auto-CLI:<br/>UID, IMEI, SIM, Mem, IMU"]
    E4 --> E5["5. I/O, CAN/RS485<br/>& RF RSSI Check"]
    E5 --> E6["6. Sleep Current<br/>Verification"]
    E6 --> E7["7. Flash Prod FW<br/>+ Lock / Verify"]
    E7 --> E8["8. Log Telemetry (DEL-07)<br/>& Print PASS Label"]
```

| Seq | Station Step | Stimulus / Command | Limit / Pass Criterion | On Failure |
| :---: | :--- | :--- | :--- | :--- |
| `1` | **Pre-Power & Short** | `3.3V` / `12V` low-current probe | `I_idle` within `[Min, Max]` mA; no short | Immediate `FAIL` + Cut Power + `NCR` |
| `2` | **Test FW Flash** | `SWD` flash `TEST_FW.bin` | Checksum / CRC32 match | Retry 1x -> `FAIL` |
| `3` | **Identity & Memory** | `TEST:ID`, `TEST:MEM` | Valid `UID`, `IMEI` (Luhn check), Flash JEDEC ID + R/W `PASS` | `FAIL` -> Quarantine |
| `4` | **Sensors & Comms** | `TEST:IMU`, `TEST:CAN`, `TEST:MODEM`, `TEST:GNSS` | `WHO_AM_I` match, CAN frame ACK, SIM `READY`, `CSQ >= threshold`, GNSS NMEA valid | `FAIL` -> Quarantine |
| `5` | **I/O & Relays** | `TEST:DOUT`, `TEST:DIN` | Jig reads back expected voltage/state on all channels | `FAIL` -> Quarantine |
| `6` | **Sleep Current** | `TEST:SLEEP 10` | `I_sleep <= Max_Sleep_mA` within `5s` | `FAIL` -> Quarantine |
| `7` | **Production FW Restore** | `SWD` flash `PROD_FW.bin` + verify | Production CRC32 match + boot heartbeat `PASS` | `FAIL` -> Do not ship |
| `8` | **Record & Label** | Upload JSON telemetry to `DEL-07` | All steps `PASS` -> Print QR/IMEI label -> Move to `FQC`/`PDI` | Never overwrite prior `FAIL` log |

---

## Part 4 — Final Test & Validation Plan Checklist (After Firmware Output Is Decided)

*Executed once `FW` locks the **released firmware output contract** (commands, telemetry payload, thresholds, boot/calibration behavior) across `HW_31`–`HW_35`.*

| Phase | Gate / Deliverable | Validation Item | Evidence Required | Sign-Off |
| :--- | :--- | :--- | :--- | :--- |
| **1. HW Basic Test (`HW_31`)** | `Gate 3` | All `T-01`..`T-11` tests executed using **final FW test output format**; ADC scaling & power budget verified against `PRS` (`DEL-01`) | Bench logs, DMM/Scope/PPK2 captures | `EHW` + `FW` |
| **2. DVP&R Execution (`HW_32`)** | `TG-5` (`DEL-06`) | Environmental (temp/humidity/vibration), Electrical (`ISO 7637-2`), EMC/ESD (`CISPR 25` / `AIS-004`), Mechanical (`IP67`) | Genuine NABL / Lab reports (`Native Upload`) | `QA` + `EHW` |
| **3. HW-FW Functionality (`HW_33`)** | `TG-4` / `Gate 3` | End-to-end functional scenarios (ignition cycles, FOTA, CAN logging, offline buffering, low-battery cutoff, watchdog recovery) | Functional test report + server/cloud logs | `FW` + `QA` |
| **4. Pilot-Run & EOL Dry Run (`HW_34`)** | `TG-7` / `Gate 4-5` | Run `10–25` pilot units through **final EOL Jig & Production FW**; verify cycle time, `FPY%`, `SPC`/`MSA` repeatability | `EOL` unit logs (`DEL-07`), `Control Plan` | `EMF` + `EOL` + `QA` |
| **5. Final Release & Dispatch (`HW_35`)** | `TG-8/9` / `Gate 6` | `FQC` + `PDI` complete; all `NCR`s (`DEL-08`) closed; As-Built `BOM`/`FW` rev locked; User/Install Guide (`DEL-12`) attached | Signed `FQC`/`PDI` + `PPAP`/`PSW` | `QA Lead` + `PM` |
