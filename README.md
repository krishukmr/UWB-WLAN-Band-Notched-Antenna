# UWB-WLAN-Band-Notched-Antenna

# Compact Metamaterial-Assisted UWB Planar Antenna with WLAN Band-Rejection

## Overview
This repository contains the 3D electromagnetic simulation files, parametric design configurations, and MATLAB material-extraction scripts for a compact ($20 \times 26 \times 1.6\text{ mm}^3$) Ultra-Wideband (UWB) planar microstrip antenna. The design integrates a U-shaped patch slot and dual Split-Ring Resonators (SRRs) to reject narrowband WLAN interference without requiring external RF filtering stages.

## Key Design Parameters
All dimensions are parameterized in CST Studio Suite (`mm`):

| Parameter | Symbol | Value (mm) | Description |
| :--- | :--- | :--- | :--- |
| Substrate Width | `Ws` | 20.0 | Dielectric substrate width |
| Substrate Length | `Ls` | 26.0 | Dielectric substrate length |
| Substrate Thickness | `h` | 1.6 | Standard PCB thickness |
| Copper Thickness | `t` | 0.035 | 1 oz annealed copper cladding |
| Patch Width | `Wp` | 16.0 | Main radiating patch width |
| Patch Length | `Lp` | 12.0 | Main radiating patch length |
| Feed Width | `Wf` | 3.0 | 50 $\Omega$ microstrip feed line width |
| Feed Length | `Lf` | 11.0 | Microstrip feed line length |
| Ground Length | `Lg` | 10.0 | Partial ground plane length |
| SRR Outer Radius | `R2` | 2.85 | Outer ring radius of SRR |
| SRR Inner Radius | `R1` | 2.60 | Inner ring radius of SRR |
| SRR Split Gap | `slit` | 0.40 | Capacitive gap in SRR |

## Simulation & Analysis Summary
* **Impedance Bandwidth & Matching:** Evaluated from 3.1 to 10.6 GHz in CST Studio Suite (Time Domain Solver). Achieved $S_{11} = -29.32\text{ dB}$ ($\text{VSWR} = 1.07$) at $3.58\text{ GHz}$ and $S_{11} = -27.34\text{ dB}$ ($\text{VSWR} = 1.09$) at $7.51\text{ GHz}$.
* **Band-Rejection Mechanism:** Surface current density reaches $81.28\text{ A/m}$ around the U-shaped slot and SRR perimeter at $5.5\text{ GHz}$, trapping electromagnetic energy and suppressing radiation in the WLAN band.
* **Metamaterial Extraction (NRW Method):** S-parameters ($S_{11}, S_{21}$) were processed in MATLAB using the Nicolson-Ross-Weir (NRW) formulation to retrieve effective permittivity ($\epsilon_{\text{eff}}$), permeability ($\mu_{\text{eff}}$), and loss tangent ($\tan\delta$).
* **Gain & Directivity:** Peak simulated gain of $4.58\text{ dBi}$ at $9\text{ GHz}$ and $4.24\text{ dBi}$ at $5\text{ GHz}$.

## Tools Used
* **3D EM Simulation:** CST Studio Suite
* **Post-Processing & Material Retrieval:** MATLAB
```[cite: 85, 97]

Would you like help drafting the clean MATLAB script (`nrw_parameter_extraction.m`) to include in your GitHub folder so the repository has runnable code alongside the CST files?
