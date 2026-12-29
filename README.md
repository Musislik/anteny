# SDARS LHCP Microstrip Patch Antenna — Simulation & Optimization Pipeline

A containerized 3D electromagnetic simulation, CAD generation, and RF post-processing pipeline for designing a **Left-Hand Circularly Polarized (LHCP)** microstrip patch antenna targeting the **SDARS band (2.320–2.345 GHz)** on an FR-4 substrate.

The workflow automates parametric OpenCASCADE geometry construction, conformal Gmsh meshing, full-wave finite-element (FEM) simulation with Adaptive Mesh Refinement (AMR) in **AWS Palace**, analytical transmission-line de-embedding, far-field polarization evaluation, and 3D **ParaView** visualization.

> **Project Status: Completed** — The final prototype (Model 4, FR-4 `urel` profile) has been designed, simulated, fabricated, and measured.
>
> **Final Report (Czech):** [docs/final-report/report.md](docs/final-report/report.md) · [PDF version (`report.pdf`)](docs/final-report/report.pdf) — analytical derivation, full-wave FEM simulations, VNA measurements, and evaluation.

---

## RF Design Specifications

| Parameter | Target / Value | Notes |
| :--- | :--- | :--- |
| **Frequency Band** | `2.320 – 2.345 GHz` | SDARS band (`B = 25 MHz`), center frequency `f_c = 2.3325 GHz` |
| **Polarization** | LHCP | Left-Hand Circular Polarization (`E_LHCP` via quadrature feed) |
| **Reflection Coefficient (`S11`)** | `< -10 dB` across band | Stretch target `< -15 dB` (`50 Ω` for Models 1 & 4; `100 Ω` per port for Models 2 & 3) |
| **Antenna Gain (`G_LHCP`)** | `>= 5.5 dBi` (+Z boresight) | Stretch target `> 6.0 dBi` |
| **Axial Ratio (`AR`)** | `< 3.0 dB` across band | Stretch target `< 1.5 dB` at `f_c` |
| **Substrate (FR-4)** | `h = 1.52 mm`, `ε_r = 4.3`, `tan δ = 0.02` | `36 μm` copper modeled as zero-thickness PEC boundary surfaces |

### Technology Stack

- **Parametric CAD & Meshing:** OpenCASCADE (`gmsh` OCC kernel) with Boolean Fragments for conformal interface meshing and localized conductor/slot refinement.
- **Full-Wave EM Solver:** [AWS Labs Palace](https://github.com/awslabs/palace) FEM solver with Adaptive Mesh Refinement (AMR), SuperLU / FGMRES linear solver, second-order absorbing air-box boundaries (`>= λ_0 / 4` clearance), and far-field sphere integration.
- **Orchestration & Post-Processing:** Python (`numpy`, `pandas`, `scipy`, `matplotlib`, `pyvista`, `meshio`) inside Docker Compose.
- **3D Field Visualization:** ParaView (`.pvd` / `.pvtu` time/frequency series and interactive phasor rotation macros).

---

## Final Results Summary

Results for the final **Model 4** design on FR-4 (`h = 1.52 mm`, `ε_r = 4.3`, `tan δ = 0.02`, `L = W = 29.95 mm`, `Δl = 18.84 mm`, `w_T = 0.30 mm`, shallow inset `2.50 mm`). Full tables, derivations, and plots are available in the Czech final report ([`report.pdf`](docs/final-report/report.pdf)).

| Metric | Specification | Simulation (Model 4, `f_c = 2.3325 GHz`) | Measurement (Fabricated Prototype) |
| :--- | :--- | :--- | :--- |
| **Reflection Coefficient (`|S11|`)** | `< -10 dB` (`2.320–2.345 GHz`) | `-22.87 dB` at `f_c` (`<= -22.75 dB` across band) | Min `-34.0 dB` at `2.222 GHz` (`-111 MHz` shift; not matched `< -10 dB` in SDARS band) |
| **Axial Ratio (`AR`, +Z)** | `< 3.0 dB` | `0.81 dB` at `f_c` (min `0.43 dB` at `2.335 GHz`; `3.61 dB` at `2.320 GHz`) | Not measured |
| **Directivity (`D_LHCP`, +Z)** | — | `7.74 dBi` at `f_c` (max `7.76 dBi` at `2.335 GHz`) | Not measured |
| **Realized Gain (`G_LHCP`, +Z)** | `>= 5.5 dBi` | `2.27 dBi` at `f_c` (`η_tot = 28.4 %`; FR-4 dielectric loss `tan δ = 0.02`) | Not measured |

| Simulated `S11` & `Z_in` (Model 4) | Simulated Gain, `AR(f)` & `XPD(f)` (Model 4) |
| :---: | :---: |
| ![Final Model 4 S-Parameters](docs/final-report/images/graf_S_parametry.png) | ![Final Model 4 Gain, AR and XPD](docs/final-report/images/graf_zisk_frekvence.png) |

| 2D Far-Field Pattern (`f = 2.335 GHz`) | Measured `|S11|` Wideband (`0.8–8.0 GHz`) |
| :---: | :---: |
| ![Final 2D Radiation Pattern](docs/final-report/images/vyzarovaci_diagram_2d.png) | ![Measured S11](docs/final-report/images/s11_musil.png) |

---

## Repository Structure

```text
.
├── assets/                     # Representative figures for documentation
│   ├── deembedding_sample.png
│   ├── geometry_top_view.png
│   ├── model4_detail.png
│   ├── model4_geometry_top_view.png
│   ├── radiation_pattern_2d.png
│   ├── radiation_pattern_3d.png
│   ├── s_parameters_sample.png
│   └── transformer_detail.png
├── docker/
│   ├── Dockerfile.palace       # Multi-stage build of AWS Palace FEM solver
│   └── Dockerfile.pipeline     # Python + Gmsh + PyVista orchestration image
├── docs/
│   ├── final-report/
│   │   ├── images/             # Simulation and VNA measurement figures
│   │   ├── report.md           # Final submitted project report (Czech)
│   │   └── report.pdf          # Final submitted project report (PDF)
│   └── Manufacturing of antennas - instructions.pdf
├── results/
│   ├── jlcpcb-np-140F/         # Alternative substrate profile and datasheet
│   └── urel/                   # UREL FR-4 fabrication profile
├── scripts/
│   ├── _env.py                 # Path helper for standalone script execution
│   ├── analyze_current_run.py  # Quick summary of the latest simulation run
│   ├── complete_postprocessing.py  # Resume post-processing after Palace AMR
│   ├── export_gerber.bat       # Gerber export helper (Windows)
│   ├── export_gerber.sh        # Gerber export helper (Linux)
│   ├── export_kicad.py         # KiCad 10 PCB/footprint exporter
│   ├── export_lhcp_gif.py      # Rotating LHCP E-field GIF generator
│   ├── export_mfg_step.bat     # Manufacturing STEP export helper (Windows)
│   ├── export_mfg_step.py      # OpenCASCADE 3D STEP manufacturing exporter
│   ├── export_mfg_step.sh      # Manufacturing STEP export helper (Linux)
│   ├── export_package.py       # Self-contained ZIP archive exporter
│   ├── generate_phase_animation.py  # PVD phase-series generator for ParaView
│   ├── paraview_dynamic_phase.py    # Interactive ParaView frequency/phase macro
│   ├── paraview_macro.py       # ParaView scene setup macro (slices & field LUT)
│   ├── plot_deembedding.py     # RP1/RP2/RP3 de-embedding diagnostic plotter
│   ├── plot_efield.py          # Headless PyVista E-field snapshot plotter
│   ├── plot_gain_frequency.py  # Gain, AR & XPD vs. frequency plotter
│   ├── plot_radiation_pattern.py    # 2D/3D LHCP/RHCP & Axial Ratio plotter
│   ├── plot_s_parameters.py    # S-parameters, isolation & Zin plotter
│   └── setup_swap.sh           # Host swap setup helper for heavy AMR runs
├── src/
│   ├── antenna_geometry.py     # Shared routing and geometry helpers
│   ├── geometry.py             # Antenna model router (Models 1–7)
│   ├── geometry_mfg.py         # Manufacturing crop marks & ID symbol geometry
│   ├── geometry_v1.py          # Model 1: 50 Ω T-junction divider patch
│   ├── geometry_v2.py          # Model 2: Dual-port 100 Ω direct inset patch
│   ├── geometry_v3.py          # Model 3: Hybrid shallow notch + λg/4 transformer
│   ├── geometry_v4.py          # Model 4: Final 50 Ω curved T-junction completion of Model 3 (LHCP)
│   ├── geometry_v5.py          # Model 5: Variant geometry
│   ├── geometry_v6.py          # Model 6: Two-port curved model (internal 100 Ω ports)
│   ├── geometry_v7.py          # Model 7: Mirrored Model 4 across Y-axis (RHCP)
│   ├── kicad_generator.py      # KiCad footprint/PCB generator
│   ├── main.py                 # Single-run pipeline CLI & orchestration
│   ├── mesh.py                 # Gmsh physical groups & adaptive mesh sizing
│   ├── palace_builder.py       # AWS Palace config.json generator
│   ├── postpro_utils.py        # .env loading, file syncing & 2-port superposition
│   ├── rf_calc.py              # Microstrip synthesis, dispersion & de-embedding
│   ├── runner.py               # Docker Compose Palace solver invocation
│   ├── sweep.py                # Unified parametric sweep CLI dispatcher
│   ├── sweep_model1.py         # Parametric sweep logic for Model 1
│   ├── sweep_model2.py         # Parametric sweep logic for Model 2
│   ├── sweep_model3.py         # Parametric sweep logic for Model 3
│   ├── sweep_model4.py         # Parametric sweep logic for Model 4
│   ├── sweep_model5.py         # Parametric sweep logic for Model 5
│   ├── sweep_model6.py         # Parametric sweep logic for Model 6
│   ├── sweep_model7.py         # Parametric sweep logic for Model 7
│   ├── tracker.py              # RF metric extraction & CSV/Markdown logging
│   └── visualization.py        # 2D geometry & transformer detail rendering
├── tests/
│   ├── test_deembedding.py     # Propagation, de-embedding & plotting tests
│   ├── test_gain_plot.py       # Gain vs. frequency plotting tests
│   ├── test_kicad_export.py    # KiCad export tests
│   ├── test_mfg_export.py      # Manufacturing marks & STEP export tests
│   ├── test_model2.py          # Model 2 RF, CAD, tracker & sweep tests
│   ├── test_model3.py          # Model 3 RF, CAD, mesh, Palace & sweep tests
│   ├── test_model4.py          # Model 4 RF, curved CAD, mesh, sweep & pipeline tests
│   ├── test_model5.py          # Model 5 tests
│   ├── test_model6.py          # Model 6 tests
│   ├── test_model7.py          # Model 7 (RHCP) tests
│   ├── test_palace_builder.py  # Palace config builder tests
│   └── test_profiles.py        # Substrate profile loading tests
├── .env.example                # Documented template configuration
├── .gitignore
├── docker-compose.yml          # Docker services (pipeline & palace worker)
├── LICENSE
├── pyproject.toml              # Pytest & Ruff configuration
├── README.md
├── requirements-dev.txt        # Local test & lint dependencies (pytest, ruff)
└── requirements.txt
```

---

## Project Status & Archive Notes

This university project (VUT Brno, FEKT — *Antennas and Radio Links*, Assignment #22) is **completed and archived** as of December 2026. The final submitted documentation and all referenced simulation/measurement figures are stored in [`docs/final-report/`](docs/final-report/) ([`report.md`](docs/final-report/report.md) and [`report.pdf`](docs/final-report/report.pdf)).

No further active development is planned. Possible future work includes adding `--from-params data/params.json` support to [`scripts/export_kicad.py`](scripts/export_kicad.py) to export KiCad PCB and footprint files directly from a simulation run's saved `params.json`.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
