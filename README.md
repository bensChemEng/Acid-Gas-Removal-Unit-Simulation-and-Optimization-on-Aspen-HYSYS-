[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Acid Gas Removal Unit (Amine-Based CO₂ Removal Unit (Unit 28)) Simulation and Optimization in a Natural Gas Processing Facility on Aspen HYSYS® (Rhourde-Nouss, Southeastern of Algeria)

## Overview
A complete HYSYS®-based numerical model was developed for the Acid Gas Removal Unit of Rhourde-Nouss's (Southeastern Algeria) in a Central Processing Facility for Natural Gas treatment using unit's specific datasheet.

## Objective
Meet the 2 mol% CO₂ sales gas specification at the Rhourde Nouss Central Processing Facility (southeastern Algeria) by optimizing the lean amine and raw gas temperatures of the amine-based Acid Gas Removal Unit (AGRU).

## Flowsheet
<p align="center">
  <img src="Images/acid-gas-removal-optimized-flowsheet.PNG" alt="Rhourde-Nouss's Natural Gas Central Processing Facility Acid Gas Removal Unit" width="1200">
  <br>
  <em>Figure 1: Rhourde-Nouss's Solved and Optimized Acid Gas Removal Unit Flowsheet.</em>
</p>

## Contents

- [Overview](#overview)
- [Objective](#objective)
- [Floswheet](#flowsheet)
- [Approach](#approach)
- [Safety Checks](#safety-checks)
- [Key Results](#key-results)
- [Tools](#tools)
- [Notes](#notes)

## Approach
- Built and converged a full amine-based AGRU flowsheet in Aspen HYSYS®.
- Calibrated the CO₂ tray efficiencies so the absorber matches industrial sour gas absorber performance with DEA/MDEA blends.
- Evaluated the effect of four operating variables: lean amine temperature, feed gas temperature, amine circulation rate and regenerator duty.

## Safety Checks
- Used phase envelope and hydrate analysis to define safe lean amine and feed gas temperature limits.
- Checked condensation and hydrate margins for the selected operating conditions.

<p align="center">
  <img src="Images/envelope_stream_analyis.png" alt="Envelope and Hydrates analysis for 2305 Stream (Coming from Compressors Boosters unit)" width="900">
  <br>
  <em>Figure 2: Envelope and Hydrates analysis for 2305 Stream (Coming from Compressors Boosters unit).</em>
</p>

## Key Result
| Parameter | Base case | Optimized | Specification |
|---|---|---|---|
| CO₂ in sweet gas | 3.7 mol% | 1.97 mol% | < 2 mol% |

## Notes
Inputs are sanitized; no confidential plant or vendor data is included.

*This repository is only a preview of some results developed under HYSYS® (No Simulation file is attached)*
