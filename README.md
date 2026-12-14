# Umeå SPR 2D model: first pellet-in-reactor results

Case `De_fields`: axisymmetric wedge of the 80 mm reactor tube, gas flowing upwards
at 0.09 m/s, 850 °C, 10 % O2, inert carrier gas (no gas-phase reactions yet).
CH pellet (562 mg) inserted at t = 10 s, 5 layers, 0D CRECK + K chemistry per layer,
prescribed pellet temperature (H1). One frame = 1 s, t = 11–60 s.

The left half of each picture is a mirror image of the right half (wedge).
Cyan circle: pellet position (the pellet is not meshed; its gas is released
into the cells there). Cyan +: FTIR probe position (10.8 mm above the basket base).

## T, O2, H2O side by side
![T O2 H2O](T_O2_H2O.gif)

- 13–17 s: drying, the steam pushes out the gas around the pellet (O2 → 0, T → pellet T).
- 24–36 s: pyrolysis, volatiles (H2O, CO2, CO, tars) push out O2 again.
- From ~36 s: char/COH2S oxidation starts, small O2 consumption.

## Temperature
![T](T.gif)

## O2
![O2](O2.gif)

## H2O
![H2O](H2O.gif)

## CO2
![CO2](CO2.gif)

Not yet in the model: gas-phase combustion (flame), heating of the pellet by the gas
(solved pellet T), flow around the pellet (it is not a solid body).
