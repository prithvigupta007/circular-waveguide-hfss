# Circular Waveguide Design at 6 GHz

This electrical engineering project analyzes a vacuum-filled circular waveguide designed for dominant TE₁₁ operation at 6 GHz. It compares analytical cutoff frequencies and modal dispersion with Ansys HFSS simulation results.

[Read the IEEE report](docs/report/EE24B040_Prithvi_Gupta.pdf) · [Download the PowerPoint presentation](docs/presentation/EE24B040_Presentation.pptx)

## Repository layout

| Path | Contents |
| --- | --- |
| [simulation/](simulation/) | Fixed-radius and parametric HFSS projects |
| [docs/report/](docs/report/) | Final project report |
| [docs/presentation/](docs/presentation/) | PowerPoint presentation |
| [results/csv/](results/csv/) | HFSS exports and data extracted from the field and convergence files |
| [results/png/](results/png/) | Geometry, field distribution, and simulation plots |

## Run the HFSS simulations

Use Ansys Electronics Desktop with an HFSS license. The project logs identify Ansys 2025 R2 (2025.2) as the version used. Extract the repository first if you downloaded it as a ZIP.

### Fixed-radius waveguide

1. In Ansys Electronics Desktop, open [EE24B040_CircularWaveguide_Final.aedt](simulation/EE24B040_CircularWaveguide_Final.aedt) using **File > Open**.
2. In the project tree, expand **HFSSDesign1 > Analysis**, right-click **Setup1**, and select **Analyze**. The saved **Sweep** spans 4–9.3 GHz in 0.05 GHz steps.
3. Expand **Results** and open the saved reports for attenuation, phase constant, and S-parameters. Compare your curves with [the exported CSVs](results/csv/).

### Parametric radius study

1. Open [EE24B040_Radius_Study.aedt](simulation/EE24B040_Radius_Study.aedt).
2. Under **HFSSDesign1 > Optimetrics**, right-click **ParametricSetup1** and select **Analyze**. The setup varies the cylinder radius `a` from 14 to 20 mm in 1 mm steps using **Setup1**.
3. Compare the phase constant across the radius variations with [the TE₁₁ export](results/csv/phase-constant-te11.csv) and [the TM₀₁ export](results/csv/phase-constant-tm01.csv).

HFSS creates a local `.aedtresults` folder when you solve a project. The repository tracks the editable projects and the reference CSV exports.

## Graphs and CSV data

The dotted vertical line on frequency plots marks the 6 GHz design frequency.

| Result | Graph | Data |
| --- | --- | --- |
| Waveguide geometry | [PNG](results/png/waveguide-geometry.png) | [HFSS model](simulation/EE24B040_CircularWaveguide_Final.aedt) |
| TE11 electric-field magnitude at the guide midpoint | [PNG](results/png/te11-field-distribution.png) | [CSV](results/csv/te11-field-magnitude.csv) |
| Input reflection (S11) | [PNG](results/png/s11-plot.png) | [CSV](results/csv/s-parameters.csv) |
| Forward transmission (S21) | [PNG](results/png/s21-plot.png) | [CSV](results/csv/s-parameters.csv) |
| Modal attenuation | [PNG](results/png/attenuation-vs-frequency.png) | [CSV](results/csv/attenuation-vs-frequency.csv) |
| Modal phase constant | [PNG](results/png/propagation-constant.png) | [CSV](results/csv/phase-constant-vs-frequency.csv) |
| Mesh convergence | [PNG](results/png/convergence-plot.png) | [CSV](results/csv/mesh-convergence.csv) |
| TE11 phase constant by radius | [PNG](results/png/phase-constant-te11.png) | [CSV](results/csv/phase-constant-te11.csv) |
| TM01 phase constant by radius | [PNG](results/png/phase-constant-tm01.png) | [CSV](results/csv/phase-constant-tm01.csv) |

## Results

| Mode | Analytical cutoff | HFSS cutoff |
| --- | ---: | ---: |
| TE₁₁ | 5.168 GHz | 5.233 GHz |
| TM₀₁ | 6.750 GHz | 6.847 GHz |
| TE₂₁ | 8.572 GHz | 8.676 GHz |

The selected waveguide radius is 17 mm. The simulated phase constant at 6 GHz is approximately 61.54 rad/m.
