# High Voltage Impulse Testing & SPD Analysis

## Executive Summary
This repository contains laboratory data and analysis for High Voltage (HV) impulse testing on Surge Protective Devices (SPDs). The project demonstrates hands-on experience with Combination Wave Generators, digital signal acquisition, and raw oscilloscope data processing to evaluate the breakdown characteristics and stray inductance of protection circuits.

## Experimental Setup & Equipment
The experimental procedure was conducted using professional high-voltage laboratory equipment:
* **Combination Wave Generator (HILO):** Configured to produce $1.2/50 \mu s$ voltage impulses (up to 24 kV) and $8/20 \mu s$ current impulses (up to 12 kA).
* **Data Acquisition:** Tektronix digital oscilloscope utilizing differential voltage measurement techniques to isolate actual SPD voltage drops from cable inductance.
* **Device Under Test (DUT):** Type 2 Surge Protective Device (SPD).

## Key Findings & Signal Analysis
By analyzing the waveforms extracted directly from the oscilloscope, several critical parameters of the HV circuit were determined:

### 1. Stray Inductance Calculation
The stray inductance of the connecting cables was calculated using the fundamental equation $V_L = L \cdot \frac{di}{dt}$. Based on the differential measurements ($V_{ab_{max}} = 770V$, $V_{SPD} = 520V$, and $di/dt = 585A / 8\mu s$), the parasitic inductance was accurately determined to be **3.42 $\mu H$**.

### 2. GDT Breakdown Characteristics
Analysis of the voltage waveform revealed the precise breakdown time of the Gas Discharge Tube (GDT). The breakdown occurred at **153.6 ns**, corresponding to a spark-over voltage of **1175 V**.

### 3. Waveform Verification (IEC Standards)
The generated impulses were verified against international standards:
* **Voltage Impulse ($1.2/50 \mu s$):** Front time $T_1 = 1.14 \mu s$ and tail time $T_2 = 50.4 \mu s$, complying with IEC 60060-1 tolerances.
* **Current Impulse ($8/20 \mu s$):** Front time $T_1 = 8.52 \mu s$ and tail time $T_2 = 23.5 \mu s$, complying with IEC 62475 tolerances.

## Raw Data (Oscilloscope Traces)
Below are samples of the raw oscilloscope captures for the Short Circuit current and the Open Circuit voltage impulses:

<p float="left">
  <img src="assets/Short Circuit.png" width="45%" title="Short Circuit 8/20us" />
  <img src="assets/open_circuit.png" width="45%" title="Open Circuit 1.2/50us" /> 
</p>

## Repository Structure
* `/data/`: Contains the compressed `.zip` archive of the raw `.csv` time-series data (12.5 GS/s sampling rate) extracted directly from the Tektronix oscilloscope.
* `/assets/`: High-resolution oscilloscope screenshots capturing the impulse waveforms.
* `/docs/`: Full comprehensive laboratory report (Documentation in Greek).
