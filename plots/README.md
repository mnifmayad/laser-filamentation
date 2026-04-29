# Plots

This folder contains the figures generated from the laser filamentation simulations. The plots are organized by physical model, from simple validation cases to the full filamentation simulation, in order to isolate the role of each physical effect.

## Organization

```text
plots/
├── diffraction only/               Linear reference case: the pulse only spreads due to diffraction, with no nonlinear effects.
├── diffraction + kerr/             Adds Kerr self-focusing: the beam can focus itself when its power is above the critical power.
├── diffraction + kerr+ mpa/        Adds multiphoton absorption: high-intensity regions lose energy, partially limiting collapse.
└── full physics/                   Complete model: diffraction, GVD, Kerr self-focusing, multiphoton absorption, plasma generation, and plasma defocusing.
    ├── critical powers comparison/ Power sweep comparing several P/Pcr values to see how input power changes collapse and plasma generation.
    ├── p_over_pcr = 5/             Main reference filamentation case, showing clear self-focusing, plasma generation, and intensity clamping.
    ├── p_over_pcr = 10/            Stronger high-power case, with earlier and more violent collapse.
    ├── z = 25mm/                   Longer propagation run used to study post-collapse dynamics.
    └── Parameters.txt              Text file containing the main physical and numerical parameters used in the simulations.
