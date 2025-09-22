# MATLAB Ion Implantation Simulation

Simple SRIM-inspired MATLAB simulation of ion implantation depth profiles in silicon.

**Features**
- Compute projected range (Rp) and straggle (ΔRp) using empirical scaling
- Plot Gaussian as-implanted profiles and save high-resolution PNG
- Export numeric profiles to CSV for each ion + energy

**How to run**
1. Open `ion_implantation_simulation.mlx` in MATLAB Live Editor.
2. Edit `ions`, `energies`, and `Q` at the top as desired.
3. Click **Run**. Outputs: `implantation_profiles.png` and CSVs in `results/`.

**Notes**
- Model is SRIM-inspired and simplified (empirical Rp scaling). See `computeRp` and `getIonMass` in the script.
- Concentration units are ions/cm^3. Rp, ΔRp are in nm.

**Author**
Anwar Hakim Tamim
