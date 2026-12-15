Extract the complete folder first. Open Startup.asc in LTspice and click Run.
The .tran directive is included. Keep all Demo_*.asy and EntryModels.lib in the same folder.
Alternatively, open Startup.cir directly and run it. It is self-contained.
Plot V(vout), V(vin) and I(RS1). View the SPICE error log after Run for measurements.
The 12 V input ramps over 1 ms. The gate profile starts at 74 ms. The 25 A load ramps from 100 to 101 ms.
Only nominal startup and loaded DC drop are demonstrated. Use the original drawing for component part numbers.
These are simplified behavioral substitutes, not manufacturer models. Input, load and auxiliary supply are inside J1/J2/J3.
Gate ramp, insertion delay, current and power limits are prescribed. Adjusting timing and PWR passives does not program this behavior.
No fault timing or latch, thermal effects, realistic ideal-diode regulation, fuse opening, SOA or surge validation.
Do not use the test with a short, reverse supply, or disabled output. The demo current sink is time-driven.
The standalone .cir was checked using ngspice. LTspice itself has not been run.
