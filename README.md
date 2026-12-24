# ⚡ Fully Differential Two-Stage Miller-Compensated OTA

<p align="center">

**Design and simulation of a fully differential two-stage Operational Transconductance Amplifier (OTA) using SCL 180 nm CMOS technology, targeting 72 dB voltage gain at 100 kHz.**

<br>

<img src="https://img.shields.io/badge/Technology-180nm%20CMOS-blue?style=for-the-badge" />
<img src="https://img.shields.io/badge/Design-Fully%20Differential-red?style=for-the-badge" />
<img src="https://img.shields.io/badge/Architecture-Two--Stage-orange?style=for-the-badge" />
<img src="https://img.shields.io/badge/Tool-Cadence%20Virtuoso-green?style=for-the-badge" />
<img src="https://img.shields.io/badge/Domain-Analog%20IC%20Design-purple?style=for-the-badge" />

</p>

---

## 📌 Overview

This project focuses on the transistor-level design and simulation of a **Fully Differential Two-Stage Miller-Compensated OTA** using SCL 180 nm CMOS technology.

The primary objective is to achieve a voltage gain of **72 dB at 100 kHz**, while maintaining stable operation through appropriate frequency compensation and common-mode regulation.

The design integrates a differential input stage, second gain stage, bias generation circuit, Miller compensation network, and Common-Mode Feedback (CMFB) circuit.

The complete circuit was designed and analyzed using **Cadence Virtuoso**.

---

## ⭐ Key Features

| Feature | Description |
| :--- | :--- |
| ⚡ **OTA Architecture** | Fully differential two-stage design |
| 🔹 **Input Stage** | Differential amplification stage |
| 📈 **Voltage Gain** | Target gain of 72 dB |
| 🔄 **Miller Compensation** | Frequency compensation for stability |
| 🎚️ **CMFB Circuit** | Output common-mode voltage regulation |
| 🔌 **Bias Generation** | Generation of required bias currents and voltages |
| 🔬 **Circuit Analysis** | AC and frequency response simulations |
| 🛠️ **Technology** | SCL 180 nm CMOS |
| 💻 **EDA Tool** | Cadence Virtuoso |

---

## 🏗️ OTA Architecture

The OTA consists of two amplification stages followed by a frequency compensation network.

### 1. Differential Input Stage

The first stage accepts differential input signals and converts the input voltage difference into differential current signals.

### 2. Second Gain Stage

The second stage provides additional voltage amplification to achieve the required overall gain.

### 3. Miller Compensation

Miller compensation capacitors and nulling resistors are incorporated to control the frequency response and improve closed-loop stability.

### 4. Common-Mode Feedback (CMFB)

The CMFB circuit senses the output common-mode voltage and adjusts the biasing of the amplifier to maintain the desired output common-mode level.

### 5. Bias Generation

The bias circuit generates the required operating currents and voltages for the different transistor stages.

---

## 🔄 Overall Design Structure

```text
             Differential Inputs
                  VIN+ / VIN-
                      |
                      v
          +-----------------------+
          | Differential Input   |
          |       Stage           |
          +-----------------------+
                      |
                      v
          +-----------------------+
          |    Second Gain Stage  |
          +-----------------------+
                      |
                      v
               Differential
                  Outputs
                 VOUT+ / VOUT-
                      |
          +-----------+-----------+
          |                       |
          v                       v
   Miller Compensation       CMFB Circuit
   Capacitors + Resistors    Common-Mode
                             Regulation

          Bias Generation Circuit
             |          |
             v          v
         Input Stage  Second Stage
```

---

## 📊 Design Specifications

| Parameter | Value |
| :--- | :--- |
| CMOS Technology | SCL 180 nm |
| Amplifier Type | Fully Differential OTA |
| Architecture | Two-Stage |
| Compensation | Miller Compensation |
| Target Voltage Gain | 72 dB |
| Target Frequency | 100 kHz |
| Compensation Capacitance | 300 fF per side |
| Nulling Resistance | 700 Ω per side |
| Bias Current | Approximately 20 µA |
| Output Common-Mode Reference | 0.5 V |
| Design Environment | Cadence Virtuoso |

---

## 📈 Simulation Results

The following nominal simulation results were obtained from the design:

| Performance Parameter | Achieved Value |
| :--- | :---: |
| Voltage Gain | 72.03 dB |
| Bandwidth | 100.1 kHz |
| Phase Margin | 62.2° |
| Unity Gain Frequency | 442 MHz |
| Power Consumption | 4.90 mW |

---

## 🔬 Simulation and Analysis

The design was evaluated through circuit simulations to study its analog performance.

The analysis focused on:

- DC operating point and transistor biasing.
- Differential voltage gain.
- Frequency response and bandwidth.
- Phase response and stability.
- Miller compensation behavior.
- Output common-mode voltage regulation using CMFB.
- Overall power consumption.

---

## 🛠️ Technologies Used

| Category | Technology |
| :--- | :--- |
| Circuit Design | Transistor-Level CMOS Design |
| CMOS Technology | SCL 180 nm |
| EDA Tool | Cadence Virtuoso |
| Amplifier | Fully Differential OTA |
| Compensation | Miller Compensation |
| Feedback | Common-Mode Feedback |
| Analysis | DC, AC and Frequency Response |

---

## 📚 Key Learning Outcomes

- Understanding fully differential amplifier architectures.
- Designing two-stage CMOS operational transconductance amplifiers.
- Understanding transistor-level gain and biasing.
- Implementing Miller frequency compensation.
- Designing and understanding common-mode feedback circuits.
- Analyzing gain, bandwidth, phase margin and power consumption.
- Using Cadence Virtuoso for analog circuit design and simulation.

---

## 📁 Project Documentation

The repository includes the project presentation, circuit explanation, and relevant design and simulation materials.

---

## 🎯 Project Highlights

```text
       FULLY DIFFERENTIAL OTA
                 |
          SCL 180 nm CMOS
                 |
        +--------+--------+
        |                 |
   Input Stage       Bias Circuit
        |
   Second Gain Stage
        |
   +----+----------------+
   |                     |
Miller Compensation     CMFB
   |                     |
   +----------+----------+
              |
      Differential Output
              |
       AC Performance
          Analysis
```

### 🔥 In One Line

> **Design and simulation of a fully differential two-stage CMOS OTA with Miller compensation and CMFB, targeting 72 dB voltage gain at 100 kHz.**

---

## 👨‍💻 Authors

**Team Members**

- BANOTH THARUN
- KUNAL MITTAL
- ZEET MANDHANA

B.Tech — Microelectronics & VLSI  
Indian Institute of Technology Mandi

---

<p align="center">

### ⭐ If you find this project useful, consider starring the repository!

**Built with Analog Design • CMOS • Cadence Virtuoso**

</p>
