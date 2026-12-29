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

## Antenna Architectures

Five antenna topologies are implemented and selectable via `ANTENNA_MODEL` in `.env` or `--model` on the CLI:

### 1. Model 1 (obsolete) — 50 Ω T-Junction Power Divider ([`src/geometry_v1.py`](src/geometry_v1.py))
- **Topology:** Single `50 Ω` input feed (`w1 ≈ 2.98 mm`) connected to a symmetric T-junction power divider splitting into two orthogonal `100 Ω` branches (`w2 ≈ 0.69 mm`, natural match `Z_in,T = 100 Ω || 100 Ω = 50 Ω`).
- **Quadrature Phasing:** The bottom branch (`E_y`) serves as the `0°` reference, while the left branch (`E_x`) adds a `λ_g / 4` (`≈ 18.66 mm` at `f_c = 2.3325 GHz`, `ε_eff ≈ 2.97`) delay section for `-90°` phase shift.
- **Tuning Parameters:** Patch dimensions (`PATCH_L`, `PATCH_W`, default `30.30 mm`), connection trace width `w3` (`w3 <= w2`), and optional inset feed (`FEED_INSET`).

### 2. Model 2 (obsolete) — Dual-Port 100 Ω Direct Inset Feed ([`src/geometry_v2.py`](src/geometry_v2.py))
- **Topology:** Decouples the two orthogonal excitations into two independent `100 Ω` lumped ports (`w_feed ≈ 0.694 mm`) feeding the bottom (`Port 1`, `E_y`) and left (`Port 2`, `E_x`) edges directly, eliminating parasitic routing coupling from the T-junction.
- **Quadrature Phasing & Excitation Modes:** Port 1 incorporates a `ΔL = λ_g / 4` (`≈ 18.66 mm`) line extension. Supports isolated single-port tuning (`DRIVEN_PORT=1` or `2`), simultaneous dual-port driving, or full two-step S-matrix superposition (`DRIVEN_PORT=all`).
- **Tuning Parameters:** Independent asymmetric inset depths (`FEED_INSET_B`, `FEED_INSET_L`, typically `4.8–5.4 mm` for `L = W = 28.80 mm`), slot gaps, and explicit feed lengths (`FEED_LEN_B`, `FEED_LEN_L`, `FEED_DELTA_L`). Because deep insets lower resonance and interact with the `λ_g / 4` delay line via impedance inversion, this architecture motivated Model 3.

### 3. Model 3 — Hybrid Two-Stage Matching ([`src/geometry_v3.py`](src/geometry_v3.py))
- **Topology (Path B):** Combines a **shallow inset notch** (`y0b = y0l ≈ 2.50 mm`, gap `g = 0.50 mm`) with an internal **quarter-wave impedance transformer** (`w_T`, `l_T ≈ λ_g / 4 ≈ 18.9–19.0 mm`) feeding an outer **`100 Ω` microstrip line** (`w_feed ≈ 0.694 mm`) with the `ΔL ≈ 18.66 mm` quadrature delay on Port 1.
- **Physical Advantage:**
  - The shallow notch reduces patch edge resistance (`R_edge ≈ 180–220 Ω`) to `~140 Ω` without distorting the orthogonal `TM_10` / `TM_01` modal currents, yielding a manufacturable transformer width (`w_T ≈ 0.42 mm` nominal for `Z_T ≈ 118.7 Ω`, tunable down to `0.30 mm`).
  - Matching occurs *before* the outer `100 Ω` feed line, so the `λ_g / 4` phase-delay section on Port 1 operates in a matched `100 Ω` environment without acting as an impedance inverter, restoring symmetry between Port 1 and Port 2.

### 4. Model 4 (LHCP Final) — Single-Port Rotated Left-Edge 50 Ω T-Junction with Smooth Curved Bends ([`src/geometry_v4.py`](src/geometry_v4.py))
- **Topology:** Completes Model 3 by combining both `100 Ω` branches (`E_y` and `E_x`) through a rotated `100 Ω || 100 Ω = 50 Ω` T-junction fed horizontally from the **left substrate edge** (`w_50 ≈ 2.98 mm`, default `FEED_50_LEN = 9.0 mm`).
- **Meanderless Smooth Arcs & Phase Balance:** Eliminates the `180°` meander completely—only three `90°` circular arcs (`FEED_BEND_RADIUS`, default `3.0 mm`) are used in total (`1` bend upward on `E_x`, `2` bends downward and right on `E_y`), plus small inner corner fillets at the T-junction (`FEED_T_FILLET_R`, default `0.8 mm`). The T-junction vertical position `y_T` is solved analytically so `E_y` exceeds `E_x` by exact `FEED_DELTA_L` (`≈ λ_g / 4 ≈ 18.66 mm`) while respecting RF clearance rules (`FEED_END_STRAIGHT = 4.6 mm >= 3h`).
- **Inherited Defaults & `.env` Parameterization:** Inherits Model 3 defaults (`PATCH_L`/`PATCH_W`, `FEED_INSET_B/L = 2.5 mm`, `FEED_INSET_GAP_B/L = 0.5 mm`, `TRANS_W = 0.42 mm`, auto `TRANS_L`, auto `FEED_DELTA_L`) while defaulting `PORT_IMPEDANCE` to `50.0 Ω` and exposing `FEED_BEND_RADIUS`, `FEED_T_FILLET_R`, `FEED_50_LEN`, `FEED_END_STRAIGHT`, `FEED_ARM_OFFSET`, `SUB_MARGIN`, and `DESIGN_FREQ_GHZ` in `.env`.

| Current Model 4 Top-Down Layout (`L = W = 29.81 mm`, `L_50 = 9.0 mm`) | Transformer, Notch & Rotated Left-Edge `50 Ω` T-Junction Detail |
| :---: | :---: |
| ![Model 4 Top View](assets/model4_geometry_top_view.png) | ![Model 4 Detail](assets/model4_detail.png) |

### 5. Model 7 (RHCP Inverted) — Mirrored Model 4 across Y-Axis ([`src/geometry_v7.py`](src/geometry_v7.py))
- **Topology & Y-Axis Mirroring ($x \to -x$):** Direct spatial reflection of Model 4 across the Y-axis. The single `50 Ω` lumped port is located on the **right substrate edge** (`x = +W_sub / 2`), feeding the rotated T-junction and the right/bottom patch edges.
- **Polarization Reversal (LHCP $\to$ RHCP):** In Model 4, the feed network excites the left edge $E_x$ with $0^\circ$ and the bottom edge $E_y$ with $-90^\circ$ (quadrature delay on $E_y$), producing counter-clockwise field rotation in $+z$ (LHCP). The spatial reflection $x \to -x$ flips $E_x \to -E_x$ ($180^\circ$ spatial flip) while leaving $E_y$ invariant, transforming the time progression to clockwise rotation looking in $+z$, which yields pure **Right-Hand Circular Polarization (RHCP)**.
- **Impedance & Tuning Invariance:** Because spatial reflection is an exact isometric transformation, all microstrip line widths, bend radii, transformer lengths, and notch depths are identical to Model 4, ensuring identical $50\ \Omega$ matching ($S_{11}$) and resonance behavior.
- **Post-Processing & Sweeps:** Supported in the unified CLI (`--model 7`), dedicated sweep runner ([`src/sweep_model7.py`](src/sweep_model7.py)), and metrics tracking in `export/sweep_results_model7.csv` and `export/sweep_results_model7.md` with RHCP maximum gain tracking.

---

## Final Results Summary

Results for the final **Model 4** design on FR-4 (`h = 1.52 mm`, `ε_r = 4.3`, `tan δ = 0.02`, `L = W = 29.95 mm`, `Δl = 18.84 mm`, `w_T = 0.30 mm`, shallow inset `2.50 mm`). Full tables, derivations, and plots are available in the Czech final report ([`report.md`](docs/final-report/report.md) / [`report.pdf`](docs/final-report/report.pdf)).

| Metric | Specification | Simulation (Model 4, `f_c = 2.3325 GHz`) | Measurement (Fabricated Prototype) |
| :--- | :--- | :--- | :--- |
| **Reflection Coefficient (`|S11|`)** | `< -10 dB` (`2.320–2.345 GHz`) | `-22.87 dB` at `f_c` (`<= -22.75 dB` across band) | Min `-34.0 dB` at `2.222 GHz` (`-111 MHz` shift; not matched `< -10 dB` in SDARS band) |
| **Axial Ratio (`AR`, +Z)** | `< 3.0 dB` | `0.81 dB` at `f_c` (min `0.43 dB` at `2.335 GHz`; `3.61 dB` at `2.320 GHz`) | Not reliably evaluated due to frequency shift |
| **Directivity (`D_LHCP`, +Z)** | — | `7.74 dBi` at `f_c` (max `7.76 dBi` at `2.335 GHz`) | Not measured |
| **Realized Gain (`G_LHCP`, +Z)** | `>= 5.5 dBi` | `2.27 dBi` at `f_c` (`η_tot = 28.4 %`; FR-4 dielectric loss `tan δ = 0.02`) | Not reliably evaluated due to frequency shift |

| Simulated `S11` & `Z_in` (Model 4) | Simulated Gain, `AR(f)` & `XPD(f)` (Model 4) |
| :---: | :---: |
| ![Final Model 4 S-Parameters](docs/final-report/images/graf_S_parametry.png) | ![Final Model 4 Gain, AR and XPD](docs/final-report/images/graf_zisk_frekvence.png) |

| 2D Far-Field Pattern (`f = 2.335 GHz`) | Measured `|S11|` Wideband (`0.8–8.0 GHz`) |
| :---: | :---: |
| ![Final 2D Radiation Pattern](docs/final-report/images/vyzarovaci_diagram_2d.png) | ![Measured S11](docs/final-report/images/s11_musil.png) |

---

## Sample Simulation Results

> **Note:** The geometry, S-parameter, and de-embedding plots below show a selected **Model 3** simulation run (`L = W = 29.95 mm`, `w_T = 0.30 mm`, `y0 = 2.50 mm`, single-port excitation on Port 2). The 2D and 3D far-field radiation pattern plots show a selected dual-port LHCP simulation run evaluated at `f = 2.333 GHz`.

| Model 3 Top-Down Layout (RP1 / RP2 / RP3) | Quarter-Wave Transformer & Shallow Notch Detail |
| :---: | :---: |
| ![Model 3 Top View](assets/geometry_top_view.png) | ![Model 3 Transformer Detail](assets/transformer_detail.png) |

| S-Parameters & Input Impedance (Model 3, Port 2) | Analytical De-Embedding RP1 → RP2 → RP3 (Model 3) |
| :---: | :---: |
| ![Sample S-Parameters](assets/s_parameters_sample.png) | ![Sample De-Embedding](assets/deembedding_sample.png) |

| 2D Polar Cuts & Axial Ratio (`f = 2.333 GHz`) | 3D LHCP Directivity Pattern (`f = 2.333 GHz`) |
| :---: | :---: |
| ![2D Radiation Pattern](assets/radiation_pattern_2d.png) | ![3D Radiation Pattern](assets/radiation_pattern_3d.png) |

---

## Quick Start

### Prerequisites
- **Docker** & **Docker Compose** (with WSL2 or Hyper-V enabled on Windows) for containerized meshing and AWS Palace FEM execution.
- **Python 3.11+** for local CAD/mesh dry-runs, post-processing scripts, and running `pytest`.
- **ParaView** (optional, local desktop) for interactive 3D field inspection and phase rotation animations.

### 1. Configure Environment Variables
Copy the template configuration file to `.env` and adjust model, substrate, frequency sweep, or mesh/AMR settings as needed:

```bash
cp .env.example .env
```

*(On Windows PowerShell / CMD: `copy .env.example .env`)*

> **Important (Docker-out-of-Docker paths):** When running the full pipeline inside the `pipeline` container (`docker compose run --rm pipeline ...`), `pipeline` launches the `palace` worker container via `/var/run/docker.sock`. Because the host Docker daemon resolves bind mounts for `palace`, `CONF_DIR` and `DATA_DIR` in `.env` must be set to **absolute host paths**. When running `python src/main.py` or `python src/sweep.py` locally with `palace` in Docker, relative paths (`CONF_DIR=.`, `DATA_DIR=./data`) work directly — on Windows, running Python locally with `palace` in Docker avoids host-path translation issues.

### 2. Build Docker Images
Build both the Python/Gmsh orchestration image (`pipeline`) and the AWS Palace FEM solver image (`palace`):

```bash
docker compose --profile worker build
```

### 3. Run a Single Simulation
Run the full CAD → Gmsh → Palace → post-processing pipeline inside the `pipeline` container (with absolute host paths for `CONF_DIR` and `DATA_DIR`), or run orchestration locally in Python with only `palace` in Docker:

```bash
# Inside the pipeline container (CONF_DIR and DATA_DIR in .env must be absolute host paths):
docker compose run --rm pipeline python src/main.py

# Or locally in Python with palace in Docker (works with relative '.' / './data', recommended on Windows):
python src/main.py
```

Common CLI overrides are available on [`src/main.py`](src/main.py) (e.g., `--model 4` or `--model 7`, `--patch-l 29.81`, `--trans-w 0.42`, `--inset-b 2.5 --inset-r 2.5`, `--bend-radius 3.0`, `--feed-50-len 9.0`, `--freq-min 2.320 --freq-max 2.345 --freq-step 0.001`, `--amr-its 2`, `--clean`). By default, port impedance automatically selects `50.0 Ω` for Models 1, 4 & 7 and `100.0 Ω` for Models 2 & 3 unless overridden via `PORT_IMPEDANCE` in `.env` or `--port-impedance`.

To generate the CAD `.step` geometry, conformal `.msh` mesh, `config.json`, and layout previews **locally without invoking the Palace Docker solver**:

```bash
python src/main.py --skip-simulation
```

### 4. Run a Parametric Sweep
Execute a parametric sweep via the unified dispatcher [`src/sweep.py`](src/sweep.py) (inside `pipeline` with absolute host paths, or locally in Python with `palace` in Docker):

```bash
docker compose run --rm pipeline python src/sweep.py
```

The dispatcher routes to the active model (`ANTENNA_MODEL` or `--model {1,2,3,4,7}`) and supports `.env` profiles (`SWEEP_PROFILE=precise` with AMR enabled or `SWEEP_PROFILE=fast` for rapid exploration), sweep targets (`--sweep-target` supporting `patch_l`, `trans_w`, `trans_l`, `delta_l`, `inset`, plus `bend_radius` and `feed_50_len` for Models 4 & 7 and `feed_lens` for Model 2; `--param {inset,patch_l}` for Model 1), explicit value overrides (such as `--patch-lengths` across Models 1–7), sweep modes (`--mode {symmetric,single_fixed,grid,manual}`), and local dry-runs (`--skip-simulation`).

### 5. Board Variant Profiles (`results/<variant>/`)
To manage multiple board manufacturers or substrate stackups without editing the root `.env`, place variant overrides in `results/<variant>/<variant>.env` (local host paths remain in root `.env`, while substrate and geometry parameters from the profile take precedence):

```bash
# Single simulation or sweep using a board variant profile:
python src/main.py --profile <variant>
python src/sweep.py --profile <variant>

# KiCad 10 PCB/footprint export into results/<variant>/kicad/:
python scripts/export_kicad.py --profile <variant>

# Gerber + drill export into results/<variant>/kicad/gerber/:
./scripts/export_gerber.sh <variant>
```

You can also activate a profile via the `ANTENNA_PROFILE=<variant>` environment variable. When a profile is active, KiCad outputs are written to `results/<variant>/kicad/antenna_model4_<variant>.kicad_pcb`, `results/<variant>/kicad/Antenna_Model4_LHCP_<variant>.kicad_mod`, and `results/<variant>/kicad/gerber/`. Without a profile, exports default to `export/kicad/`.

### 6. Manufacturing Preparation (VUT Prototype Instructions)
To generate manufacturing data fulfilling the VUT prototype antenna fabrication requirements ([`docs/Manufacturing of antennas - instructions.pdf`](docs/Manufacturing%20of%20antennas%20-%20instructions.pdf)):

- **3D STEP Model Export:**
  Generates an isolated CAD model in standard ISO 10303 STEP format with the top conductor surface at $z = 0$, 8 corner crop cubes of height $h$, identification symbol (`PM.`), horizontal reflection ($x \to -x$), and all substrate/air/port entities stripped:
  ```bash
  # Run via Docker pipeline container (recommended, includes Gmsh OpenCASCADE):
  ./scripts/export_mfg_step.sh [variant]

  # Or run directly via Python CLI (if gmsh is installed locally):
  python scripts/export_mfg_step.py [--profile <variant>] [--ident-symbol "PM."] [--output <path>]
  ```
  *(Output: `export/vut_mfg/antenna_model4_mfg_PM.step`)*

- **KiCad 10 Manufacturing Board (.kicad_pcb):**
  Generates the PCB containing bare copper corner crop marks on `F.Cu`/`F.Mask` (serving as optical guides for shearing/milling the board to final dimensions) and the `PM.` identification symbol, with optional horizontal reflection (`--mirror`) for photolithography transparency printing:
  ```bash
  # Generate manufacturing PCB with corner marks and PM. mark:
  python scripts/export_kicad.py --mfg-vut --ident-symbol "PM."

  # Generate mirrored version for direct emulsion-down exposure:
  python scripts/export_kicad.py --mfg-vut --ident-symbol "PM." --mirror
  ```

### 7. Run Tests
Install local development dependencies from [`requirements-dev.txt`](requirements-dev.txt) and verify analytical RF calculations, de-embedding math, CAD/mesh generation, Palace config generation, plotting rules, and code linting:

```bash
pip install -r requirements-dev.txt
python -m pytest -v
ruff check .
```

---

## Post-Processing & Analysis

### Summary Tables (`export/`)
Each simulation and sweep step automatically extracts RF metrics in [`src/tracker.py`](src/tracker.py) and appends structured logs into `export/`:
- **Model 1:** (obsolete) `export/sweep_results.csv` and `export/sweep_results.md`
- **Model 2:** (obsolete) `export/sweep_results_model2.csv` and `export/sweep_results_model2.md`
- **Model 3:** `export/sweep_results_model3.csv` and `export/sweep_results_model3.md`
- **Model 4:** `export/sweep_results_model4.csv` and `export/sweep_results_model4.md`
- **Model 7:** `export/sweep_results_model7.csv` and `export/sweep_results_model7.md` (RHCP metrics)

Tracked metrics include resonant frequencies (`f0`, `f0_b`, `f0_l`), reflection minima (`S11_min`, `S22_min`), `-10 dB` impedance bandwidth, port input impedance (`Zin`), LHCP/RHCP gain (`Gain_LHCP`, `Gain_max_LHCP` and `fGainMaxLhcp`), Axial Ratio (`AR`), and polarization sense. When `SWEEP_EXPORT_EACH=true`, each step can also archive plots, CAD geometry, and solver configs into a self-contained ZIP package.

### Analytical De-Embedding (RP1 / RP2 / RP3)
To separate feed-network behavior from intrinsic patch resonance, [`src/rf_calc.py`](src/rf_calc.py) (`calculate_deembedding_model3`) and [`scripts/plot_deembedding.py`](scripts/plot_deembedding.py) analytically de-embed complex impedance across three reference planes:

```text
[RP1: 100 Ω Port] --- (100 Ω line L_100) ---> [RP2: Transformer Terminal] --- (λg/4 Transformer w_T, l_T) ---> [RP3: Patch Notch Input]
```

1. **RP1 (Input Port):** Displays port impedance `Z_in` (`Re` and `Im` with `100 Ω` reference) and reflection `|S11|` / `|S22|` in dB alongside cross-port coupling/isolation (`|S21|` / `|S12|`).
2. **RP2 (Transformer Terminal):** Subtracts the outer `100 Ω` microstrip section (`L_100`), plotting `Z_RP2` (target `100 + j0 Ω`) and local reflection `|Γ_RP2|` to verify transformer performance.
3. **RP3 (Patch Input at Notch):** Subtracts the quarter-wave transformer (`w_T`, `l_T`; for Model 2, `l_T = 0` so RP2 coincides with RP3) to extract the intrinsic patch impedance `Z_patch` (nominal `~140 Ω` for `y0 = 2.5 mm`), automatically detects intrinsic resonance `f0` at `Im{Z_patch} = 0`, and plots local reflection `|Γ_patch|`.

For single-port excitation (`DRIVEN_PORT=1` or `2`), only the active port chain is plotted (plus cross-port isolation on RP1). For dual-port excitation (`DRIVEN_PORT=all`), both polarizations are rendered side-by-side (`--layout split`) or combined (`--layout compact`).

### Post-Processing Scripts (`scripts/`)
The standalone tools follow three distinct CLI interfaces depending on their inputs (likewise, [`src/visualization.py`](src/visualization.py) accepts an optional directory, `params.json`, or output `.png` path, defaulting to reading `DATA_DIR/params.json` and writing `DATA_DIR/geometry_iso.png`):

1. **Simulation / export directory plotters** — Accept an optional simulation or exported run directory (e.g., `export/<run_dir>`), defaulting to `DATA_DIR/postpro` (falling back to `DATA_DIR`) as configured in `.env`:
   - [`scripts/plot_s_parameters.py`](scripts/plot_s_parameters.py) — Plots `S11`, `S22`, cross-port isolation `S21`/`S12`, and port input impedance (`plot_s_parameters.png` and individual sub-plots in `plots/`):
     ```bash
     python scripts/plot_s_parameters.py [export/<run_dir>]
     ```
   - [`scripts/plot_radiation_pattern.py`](scripts/plot_radiation_pattern.py) — Evaluates spherical `E_theta`/`E_phi`, LHCP/RHCP directivity in dBi, and Axial Ratio from `farfield-rE.csv`, generating `radiation_pattern_2d.png` (X-Z and Y-Z polar cuts + AR vs. θ) and `radiation_pattern_3d.png`:
     ```bash
     python scripts/plot_radiation_pattern.py [export/<run_dir>] [--freq 2.333]
     ```
   - [`scripts/plot_deembedding.py`](scripts/plot_deembedding.py) — Computes and plots the RP1/RP2/RP3 impedance de-embedding diagnostics (`plot_deembedding.png`):
     ```bash
     python scripts/plot_deembedding.py [export/<run_dir>] [--layout split]
     ```

2. **ZIP archive packager** — Packages simulation outputs from `DATA_DIR` and accepts an optional output ZIP name (positional `filename` or `-n` / `--name`), writing into `EXPORT_DIR` (default `export/`, auto-incremented as `antenna_export_<N>.zip` when omitted):
   - [`scripts/export_package.py`](scripts/export_package.py) — Bundles `.pvtu`/`.pvd` field datasets, `antenna_model.step`, CSV outputs, generated plots, and `paraview_dynamic_phase.py` into a portable ZIP archive:
     ```bash
     python scripts/export_package.py [filename]
     python scripts/export_package.py --name antenna_run.zip
     ```

3. **3D field visualization tools** — [`scripts/export_lhcp_gif.py`](scripts/export_lhcp_gif.py) and [`scripts/plot_efield.py`](scripts/plot_efield.py) accept optional input `.pvtu`/`.vtu` and output file paths (defaulting to the middle `Cycle*` file under `DATA_DIR/postpro/paraview/driven_boundary`), while [`scripts/generate_phase_animation.py`](scripts/generate_phase_animation.py) runs via `pvpython` with no CLI arguments:
   - [`scripts/export_lhcp_gif.py`](scripts/export_lhcp_gif.py) — Renders an animated GIF (`DATA_DIR/postpro/lhcp_rotation.gif` by default) showing instantaneous rotating electric field `E(ωt) = E_re cos(ωt) - E_im sin(ωt)` across a full `360°` cycle:
     ```bash
     python scripts/export_lhcp_gif.py [path/to/data.pvtu [output.gif]]
     ```
   - [`scripts/plot_efield.py`](scripts/plot_efield.py) — Renders an off-screen PyVista isometric E-field snapshot (`DATA_DIR/postpro/efield.png` by default):
     ```bash
     python scripts/plot_efield.py [path/to/data.pvtu [output.png]]
     ```
   - [`scripts/generate_phase_animation.py`](scripts/generate_phase_animation.py) — Generates a `phase_animation.pvd` time-series under `DATA_DIR/postpro/paraview/phase_animation/` (reads `DATA_DIR` from `.env`, no CLI arguments):
     ```bash
     pvpython scripts/generate_phase_animation.py
     ```

### ParaView 3D Visualization
When `SAVE_STEP=1` is enabled, Palace writes `.pvd` / `.pvtu` surface and volume field files to `data/postpro/paraview/`. Two macros are provided under `scripts/` (run inside ParaView via **Tools → Python Shell → Run Script**):
- [`scripts/paraview_macro.py`](scripts/paraview_macro.py) — Resets the ParaView scene, loads `driven_boundary.pvd` (or `driven.pvd`), adds a domain bounding box, creates a horizontal slice in the patch plane (`z = sub_h`) colored by `|E_real|`, and prepares a vertical X-Z radiation slice.
- [`scripts/paraview_dynamic_phase.py`](scripts/paraview_dynamic_phase.py) — Sets up real-time GPU-evaluated phasor animation (`0°–360°` rotation via ParaView's Play button) with vector glyphs (`E_phase`) and an interactive on-screen frequency slider (`2.320–2.345 GHz`).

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
