
# CMOS vs GDI Logic Style Comparison (90nm Technology)

## 📌 Overview

This project presents a detailed comparative analysis of CMOS and Gate Diffusion Input (GDI) logic styles implemented in 90nm technology using Cadence Virtuoso and Spectre simulator.

The objective of this work is to evaluate propagation delay, voltage swing behavior, and power consumption under identical simulation conditions.

Both logic styles are analyzed using transient simulation and 50% threshold delay extraction methodology.

---

## 🎯 Objectives

- Design CMOS AND gate (6-transistor implementation)
- Design GDI AND gate (2-transistor implementation)
- Perform transient simulation
- Extract propagation delay (tPHL, tPLH)
- Measure average power consumption
- Compute Power Delay Product (PDP)
- Compare performance trade-offs

---

## ⚙️ Simulation Environment

| Parameter | Value |
|------------|--------|
| Technology | 90nm CMOS |
| Supply Voltage (VDD) | 1.2 V |
| Load Capacitance | 10 fF |
| Analysis Type | Transient |
| Delay Threshold | 50% of VDD (0.6V) |
| Simulator | Cadence Spectre |
| Tool | Cadence Virtuoso IC617 |

---

## 🧠 Gate Implementations

### 🔹 CMOS AND Gate
- Implemented using NAND + Inverter topology
- Total Transistors: 6
- Full rail-to-rail voltage swing
- Strong drive capability

### 🔹 GDI AND Gate
- Implemented using basic GDI cell
- Total Transistors: 2
- Reduced transistor count
- Observed threshold voltage degradation

---

## 📊 Measured Results

### 🔹 CMOS AND Gate

| Parameter | Value |
|------------|--------|
| tPHL | 81.2 ps |
| tPLH | 136.9 ps |
| **Average Delay** | **109 ps** |

---

### 🔹 GDI AND Gate

| Parameter | Value |
|------------|--------|
| tPHL | 391 ps |
| tPLH | 390 ps |
| **Average Delay** | **≈ 391 ps** |
| **Average Power** | 20.99 µW |
| **PDP** | 27.7 fJ |

---

## 📈 Comparative Analysis

| Metric | CMOS AND | GDI AND |
|---------|-----------|-----------|
| Transistor Count | 6 | 2 |
| Average Delay | 109 ps | 391 ps |
| Voltage Swing | Full | Degraded |
| Power | Moderate | Lower |
| Area | Larger | Smaller |

---

## 🔬 Key Observations

- CMOS logic provides significantly lower propagation delay under identical loading conditions.
- GDI logic reduces transistor count and area.
- GDI output experiences threshold voltage degradation.
- Delay in GDI increases due to weak logic levels.
- CMOS demonstrates ~72% faster operation in this simulation setup.

---

## 📁 Repository Structure
