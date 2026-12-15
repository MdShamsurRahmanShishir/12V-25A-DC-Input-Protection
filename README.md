# 12 V / 25 A DC Input Protection Circuit

## Project Overview

This project presents a DC power-entry protection circuit designed
for a nominal 12 V supply with a continuous load current of 25 A.

The design incorporates reverse polarity protection, transient
voltage suppression, controlled startup, overload protection
and short-circuit protection.

## Circuit Schematic

![Circuit Diagram](12V-25A-DC-Input-Protection/Circuit_12V.png)

## Design Specifications

| Parameter | Value |
|---|---|
| Nominal Input Voltage | 12 V DC |
| Operating Voltage Range | 10.8–13.2 V |
| Continuous Load Current | 25 A |
| Nominal Power | 300 W |
| Current Limit | 36.7 A |
| Estimated Inrush Current | 0.75 A |
| Estimated Conduction Loss | 3.31 W |
| Estimated Voltage Drop | 132.5 mV |

## 1. Altium Designer

The electrical schematic was developed using Altium Designer.
The design uses an LTC4359 ideal-diode controller for reverse
polarity protection and an LM5069-1 hot-swap controller for
current limiting, controlled startup and fault isolation.

External N-channel MOSFETs minimise conduction losses, while
a bidirectional TVS diode provides transient voltage suppression.

### Design Files

- [Altium Schematic](12V-25A-DC-Input-Protection/PowerEntry_12V_25A.SchDoc)
- [Schematic PDF](12V-25A-DC-Input-Protection/Circuit_12V.pdf)
- [Circuit Image](12V-25A-DC-Input-Protection/Circuit_12V.png)

## 2. LTspice Simulation

A simplified behavioural model was developed to demonstrate
the startup response and steady-state voltage drop under
a 25 A load.

The model uses predefined control behaviour and equivalent
component characteristics. Detailed fault response, surge
protection and thermal performance require further verification.

### Simulation Files

- [LTspice Schematic](12V-25A-DC-Input-Protection/12V_25A_LT_Spice/12V_25A.asc)
- [Simulation Models](12V-25A-DC-Input-Protection/12V_25A_LT_Spice/EntryModels.lib)
- [Complete LTspice Folder](12V-25A-DC-Input-Protection/12V_25A_LT_Spice/)

## Key Components

| Component | Part Number | Function |
|---|---|---|
| U1 | LTC4359IMS8#PBF | Reverse polarity protection |
| U2 | LM5069MM-1/NOPB | Hot-swap controller |
| Q1 | BSC016N06NS | Reverse protection MOSFET |
| Q2 | IPT008N06NM5LF | Linear-mode MOSFET |
| D1 | SMCJ15CA | Surge suppression |
| RS1 | WSLP39211L500FEA | Current sensing |
| F1 | 0498040.M | Backup fuse |

## Software Used

- Altium Designer
- LTspice

## Development Status

Schematic design and preliminary engineering calculations
completed. Hardware implementation and experimental
validation are outside the current project scope.

## Author

**MD Shamsur Rahman Shishir**

MSc Electronic Engineering  
Specialisation in Power Electronic Engineering  
FH JOANNEUM, Austria
