# 3D Ionizing Radiation Simulator

An interactive, single-file 3D physics laboratory built with **Three.js** and **inline CSS** to simulate ionizing radiation sources, electromagnetic deflection, non-shielding material interactions, ambient atomic ionization, and radiation-induced high-voltage (HV) spark-gap breakdowns.

- **Live / Project Link:** `https://heaven-livver.github.io/3D-Ionizing-Radiation-Simulator/`
- **Repository:** `https://github.com/heaven-livver/3D-Ionizing-Radiation-Simulator`

## Features

- **Radiation Sources:** Alpha ($\alpha$), Beta ($\beta^-$), Gamma ($\gamma$), Neutron ($n$), and X-Ray apparatuses with energy and attenuation controls.
- **Electromagnetic & Lorentz Physics:** Corrected $\pm Y$ magnetic field indicators, right-hand rule deflection ($v \times B$), electric field controls, and live force vector feedback.
- **Material Interaction Targets (Beyond Shielding):** Air/Gas ionization, Gold Foil (Rutherford scattering), Silicon PIN (induced current telemetry), ZnS/NaI Scintillator (luminescence), and Water/Tissue (Cherenkov emission for high-energy Beta).
- **Ambient Atomic Ionization:** 3D gas atoms that react to nearby trajectories with electron-ejection flashes and live ionization readouts.
- **Paschen's Law HV Spark-Gap:** Adjustable electrode gap, applied voltage, and source distance showing baseline vs. radiation-lowered breakdown voltage and 3D plasma arcs.
- **Self-Contained UI:** 100% inline CSS dark-mode glassmorphism HUD layered over a full-viewport WebGL canvas (no external CSS framework required).

## Usage

1. Clone or download the repository.
2. Open `radiation_simulator_3d.html` in a modern WebGL-capable browser (or serve it via GitHub Pages).
3. Drag to orbit, scroll to zoom, switch radiation types from the top bar, and adjust E/B fields, target materials, and HV gap parameters in the side panels.

## Project Structure

```text
├── radiation_simulator_3d.html   # Standalone 3D simulator + inline CSS + Three.js logic
└── README.md
