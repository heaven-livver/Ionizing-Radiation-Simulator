# 3D Ionizing Radiation Simulator

Interactive 3D physics laboratory built with **Three.js** and **inline CSS** for simulating ionizing radiation sources, Lorentz deflection, material interactions, ambient atomic ionization, and radiation-induced high-voltage (HV) spark-gap breakdowns.

[![Launch Simulator](https://img.shields.io/badge/Launch%20Simulator-GitHub%20Pages-0284c7?style=for-the-badge)](https://heaven-livver.github.io/Ionizing-Radiation-Simulator)

## Features

- **Sources:** Alpha ($\alpha$), Beta ($\beta^-$), Gamma ($\gamma$), Neutron ($n$), and X-Ray emitters with energy and shielding attenuation.
- **E/B & Lorentz Physics:** Aligned $\pm Y$ magnetic field arrows, right-hand rule deflection ($v \times B$), electric field controls, and force vectors.
- **Material Interactions:** Air/Gas ionization, Gold Foil (Rutherford scattering), Silicon PIN (induced current), ZnS/NaI Scintillator (luminescence), and Water/Tissue (Cherenkov glow).
- **Atomic Ionization:** 3D gas atoms flashing with ejected electron sparks and ionization telemetry.
- **Paschen HV Spark-Gap:** Adjustable gap, applied voltage, and source distance with baseline vs. effective breakdown voltage and 3D plasma arcs.
- **Zero External CSS:** Self-contained single-file HTML (`radiation_simulator_3d.html`) with inline dark-mode glassmorphism UI over WebGL.

## Run Locally

Open `radiation_simulator_3d.html` in a WebGL-enabled browser, or publish the repository with GitHub Pages at [https://heavenlivver.github.io/Ionizing-Radiation-Simulator](https://heavenlivver.github.io/Ionizing-Radiation-Simulator).

## Files

```text
├── radiation_simulator_3d.html
└── README.md
