# 12 V / 25 A DC input protection

[Altium schematic](PowerEntry_12V_25A.SchDoc) · [Zoomable circuit diagram](Circuit_12V.pdf) · [LTspice files](12V_25A_LT_Spice/)

This project proposes a protected DC input for a board drawing up to 25 A continuously from a nominal 12 V supply. The assumed operating range is 10.8–13.2 V.

![Power path and controller connections](Circuit_12V.png)

## Altium Designer

The [editable schematic](PowerEntry_12V_25A.SchDoc) shows the power path, controller pins and supporting networks. F1 provides backup protection. The bidirectional SMCJ15CA suppresses short input surges, while the LTC4359 and Q1 block reversed input polarity. The LM5069-1 drives a linear-mode MOSFET to control startup and disconnect a persistent fault. After a fault, remove the cause before resetting power.

| Design check | Estimate |
|---|---|
| Continuous load | 25 A |
| Nominal current limit | 55 mV / 1.5 mΩ ≈ 36.7 A |
| Path voltage drop at 25 A | 25 A × 5.3 mΩ ≈ 133 mV |
| Path loss at 25 A | 25² × 0.0053 ≈ 3.31 W |

The loss estimate uses cold fuse resistance and MOSFET ratings at 25 °C. It excludes copper and connectors.

## LTspice startup demonstration

The [LTspice schematic](12V_25A_LT_Spice/Startup.asc) uses simplified behavioural models to illustrate startup and the output voltage drop when a 25 A load is applied. The gate ramp and limiting behaviour are preset. Changing the timing components alone will not reprogram the model.

1. Download and extract the repository. Keep the .asy files and EntryModels.lib beside Startup.asc.
2. Open Startup.asc in LTspice and click Run. Alternatively, open the [standalone netlist](12V_25A_LT_Spice/Startup.cir).
3. Plot V(vin), V(vout) and I(RS1). The load ramps from 0 to 25 A between 100 and 101 ms.

The equivalent netlist gave 11.8675 V at 115 ms in ngspice. This is a model result. Fault timing, reverse polarity, surge survival and thermal performance require separate verification. No hardware measurements are included.

## Controller datasheets

- [Analog Devices LTC4359](https://www.analog.com/media/en/technical-documentation/data-sheets/ltc4359.pdf)
- [Texas Instruments LM5069](https://www.ti.com/lit/ds/symlink/lm5069.pdf)
