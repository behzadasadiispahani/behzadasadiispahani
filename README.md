### Hi there, I'm Behzad Asadi Isfahani 👋
Senior Embedded Systems Engineer with 15+ years of combined experience across software development, electronics hardware design, and embedded firmware. Specializing in Hardware/PCB Design, Bare-Metal & RTOS Firmware, and High-Reliability Systems across industrial automation, power electronics, and aerospace (CubeSat/Micro-satellite) applications. Focused on taking hardware products from schematic capture and multi-layer PCB layout to deterministic firmware and companion diagnostic software.

**Embedded Systems Engineer** specializing in **Hardware/PCB Design**, **Bare-Metal & RTOS Firmware**, and **Industrial Control Systems**. Focused on taking hardware products from schematic capture and multi-layer PCB layout to deterministic firmware and companion diagnostic software.

---

### 🛠️ Core Engineering Competencies

* **Microcontrollers & Digital Signal Controllers (DSCs):** STMicroelectronics (`STM32H7`, `STM32F4/F1`), Texas Instruments (`TMS320`), Microchip (`PIC`/`dsPIC`)
* **Firmware & Toolchains:** Embedded C, STM32CubeMX / HAL / LL / FreeRTOS, Keil MDK, IAR Embedded Workbench, TI Code Composer Studio (CCS), MPLAB X
* **Hardware & PCB Design:** Altium Designer, Multi-rail Power Management (Buck/Boost, Isolated DC-DC), High-Side Current Sensing, ADC Interfacing & Sensor Integration, EMI/EMC Filtering
* **Industrial Interfaces & Protocols:** RS232, RS485/RS422, CAN, SPI, I2C, UART (DMA-driven telemetry), Ethernet (UDP/IP, DHCP, ARP)
* **Companion Software:** C# (.NET / WPF & WinForms) for real-time telemetry & hardware testing, Android application development

---

### 📌 Featured Project

- **[End-to-End Cellular IoT Automation Controller (STM32F407, .NET WCF & Android)](https://github.com/behzadasadiispahani/end-to-end-cellular-iot-controller)** — Custom 10-channel industrial automation & telemetry controller built on **STM32F407ZGT6** featuring 2500 Vrms opto-isolated inputs, 10 power relays, 24V line voltage monitoring, **SIM808** GSM/GPRS/GPS, and dual **AT45DB321** SPI DataFlash (`64-Mbit`). Runs **FreeRTOS** firmware with a partitioned flash FIFO packet queue and self-cleaning UART ring-buffer parser, paired with a **.NET WCF / SQL Server** store-and-forward broker and a **Java Android** client with field-level state synchronization.

| Assembled Hardware Prototype | End-to-End System Architecture | Android Automation Client |
| :---: | :---: | :---: |
| <img src="https://github.com/behzadasadiispahani/end-to-end-cellular-iot-controller/blob/main/docs/hardware/AssembledTop.JPG" width="280" alt="Assembled Cellular IoT Controller"> | <img src="https://github.com/behzadasadiispahani/end-to-end-cellular-iot-controller/blob/main/docs/architecture/system-architecture.png" width="310" alt="End-to-End System Architecture"> | <img src="https://github.com/behzadasadiispahani/end-to-end-cellular-iot-controller/blob/main/docs/android-ui/ProgramsActivated.png" width="135" alt="Android Automation UI"> |
| *Assembled STM32F407 Controller (Industrial Enclosure)* | *Cellular Store-and-Forward & Offline Local Architecture* | *Mobile Output Scheduler & Telemetry UI* |

---

- **[Distributed CAN Bus Industrial Control & Engine Test Panel (STM32F103, STM32H743 & C# WPF)](https://github.com/behzadasadiispahani/distributed-can-bus-control-panel)** *(In Progress ~60%)* — Two-tier heterogeneous **CAN Bus** automation and engine-telemetry architecture integrating **30 uniform `STM32F103` nodes** (1 Master + 29 Slaves with pull-up/down hardware strapping, dynamic plug-and-play CAN addressing, internal Flash routing tables, and Local/Remote relay safety interlocks) alongside a high-speed **`STM32H743` engine acquisition node** (`CAN`, `RS232/422/485`, `ADC/PWM`) and a **C# WPF** commissioning and telemetry logging suite.

| 31-Node Heterogeneous CAN Architecture | Tested `STM32F103` Node Stack | Control Panel Chassis (In Progress) |
| :---: | :---: | :---: |
| <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/architecture/can-network-architecture.png" width="320" alt="31-Node CAN Bus Architecture"> | <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/hardware/stm32f103-node-stack.JPG" width="155" alt="Stacked STM32F103 CAN Nodes"> | <img src="https://github.com/behzadasadiispahani/distributed-can-bus-control-panel/blob/main/docs/hardware/control-panel-enclosure.JPG" width="260" alt="Control Panel Enclosure"> |
| *Two-tier CAN bus, dynamic addressing & safety gating* | *5 verified `STM32F103` boards on CAN bus + RS232* | *Panel front chassis with 7-seg & throttle cutouts* |

---

* **[Dual-Channel Servo Controller & Telemetry Logger](https://github.com/behzadasadiispahani/stm32h-dual-channel-servo-controller)** — Custom *STM32H743* carrier board featuring programmable power rails (`LM5116` + digital potentiometer), precision shunt current monitoring (`INA240`), and a **C# WPF** desktop suite (*Servo Adjuster*) for automated endurance testing and telemetry logging.

---

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/stm32h-dual-channel-servo-controller/blob/main/Hardware/Front.png" alt="Custom STM32H743 PCB" width="100%"/>
      <br />
      <sub><b>Custom STM32H743 Carrier Board</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/stm32h-dual-channel-servo-controller/blob/main/Console/UI%20Servo%20Adj.png" alt="Servo Adjuster WPF UI" width="100%"/>
      <br />
      <sub><b>C# WPF Telemetry & Testing Suite</b></sub>
    </td>
  </tr>
</table>

---

* **[Two-Wheeled Self-Balancing BLDC Hub Motor Platform (dsPIC30F4011)](https://github.com/behzadasadiispahani/Self-Balancing-BLDC-Platform-dsPIC30F)** —  R&D electric mobility platform spanning a distributed 3-board prototype (ADXL203 accelerometer, dual-UART 0xDA protocol) on a machined PTFE testbed and a consolidated 12-MOSFET dual-inverter PCB (IRFP3710, TLP-250 gate isolation, ACS712-30A current sensing), running bare-metal 10 kHz MCPWM and Hall-sensored/sensorless BLDC firmware.

---

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/Self-Balancing-BLDC-Platform-dsPIC30F/blob/main/Version2_2021/Hardware/Wheelchair-top.png" alt="" width="100%"/>
      <br />
      <sub><b>Integrated Dual-Inverter 12-MOSFET BLDC Controller PCB</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/Self-Balancing-BLDC-Platform-dsPIC30F/blob/main/Version1_2014/Hardware/rig_motor_mounted.JPG" alt="" width="100%"/>
      <br />
      <sub><b>350W BLDC Hub Motor Mounted on Machined PTFE Test Rig</b></sub>
    </td>
  </tr>
</table>

---

* **[Industrial Voltage Monitoring & GPS Telemetry System (dsPIC30F, SIM808 & C#)](https://github.com/behzadasadiispahani/Industrial-Voltage-Monitoring-GPS-Telemetry)** — Custom **dsPIC30F4011** board featuring 4-channel transformer-isolated analog inputs, a bare-metal **Ethernet/UDP/DHCP** stack (**ENC424J600**), **SIM808** GNSS/GSM telemetry, and a **C# WinForms** real-time waveform visualizer.

---

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/Industrial-Voltage-Monitoring-GPS-Telemetry/blob/main/Hardware/Top%201.png" alt="Custom dsPIC30F4011 PCB" width="100%"/>
      <br />
      <sub><b>Custom dsPIC30F4011 & ENC424J600 Ethernet PCB</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/Industrial-Voltage-Monitoring-GPS-Telemetry/blob/main/Software/UI.jpg" alt="C# Telemetry & Waveform UI" width="100%"/>
      <br />
      <sub><b>C# WinForms UDP Telemetry & Waveform Visualizer</b></sub>
    </td>
  </tr>
</table>

---
 
* **[Wireless Dual Coreless Motor Controller & Telemetry System](https://github.com/behzadasadiispahani/embedded-ble-motor-telemetry)** — Custom compact 2-layer PCB (`V0310HC`) and bare-metal **PIC16F1829** firmware driving dual high-speed coreless DC motors via **10 kHz ECCP PWM**, paired with FVR-referenced ADC current/voltage telemetry, WDT fail-safe, and a **Java Android** IMU flight-control app over a custom binary Bluetooth protocol.

https://github.com/user-attachments/assets/ca1b1c11-036f-485f-8adf-d2834f0cb1cf

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/embedded-ble-motor-telemetry/blob/main/Hardware/Schematic.png" alt="" width="100%"/>
      <br />
      <sub><b> Circuit Schematic (PIC16F1829 & Power Stage)</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/behzadasadiispahani/embedded-ble-motor-telemetry/blob/main/Hardware/Top.png" alt="" width="100%"/>
      <br />
      <sub><b>Custom 2-Layer PCB Layout (Top View)</b></sub>
    </td>
  </tr>
</table>

---

• Aerospace / CubeSat & Micro-Satellite Subsystems (High-Reliability Hardware & Firmware) (Proprietary / NDA) — Contributed to the architecture, fault-tolerant hardware design, and deterministic embedded firmware for CubeSat and nano-satellite subsystems. Focused on power management, EMI/EMC resilience, and mission-critical reliability. (Source code and schematics are withheld under corporate NDA; publicly released hardware visuals and project details are available on my LinkedIn Profile).

---

### 📫 Connect With Me
* **Email:** BehzadAsadiIspahani [at] Gmail.com
* **LinkedIn:** [Behzad Asadi Isfahani](https://www.linkedin.com/in/behzadisfahani)
* **Location:** Isfahan  (Open to Relocation to Sweden / EU)
* **Work Authorization:** Visa Sponsorship Required
