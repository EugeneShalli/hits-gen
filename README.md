# hits-gen

End-to-end pipeline for generating tracker-detector data for high-energy
physics machine-learning research. It produces TrackML-style CSV datasets from
Monte-Carlo events generated with Pythia.

The default physics setup is **ttH (H → bb̄)** as signal against **tt̄ (+ jets)**
as background, simulated in a generic silicon tracker inside a 2T solenoidal field.

This repository was used to generate the training and evaluation datasets for the
**Higgsformer** paper:

> Sascha Caron, Polina Moskvitina, Roberto Ruiz de Austri, Eugene Shalugin,
> *Hits to Higgs: Hit-Level Higgs Classification from Raw LHC Detector Data
> Using Higgsformer*, [arXiv:2508.19190](https://arxiv.org/abs/2508.19190) (2025).

If you use this code or the datasets it produces in academic work, please cite
the paper (see [Citation](#citation) below).

## Overview

Pipeline consists of 4 stages, each implemented in a standalone script, and used in a single Jupyter notebook for easy full chain generation:

1. **Event generation (Pythia 8)** — `pythia_signal_background_v_1_0.py`
   Generates hard-scatter events for the signal (`gg → ttH`, `qq̄ → ttH`, with H → bb̄)
   and for the tt̄ background, with ISR/FSR parton shower and a Gaussian primary-vertex
   smearing. Events are written as ROOT particle/vertex files, CSV, and HepMC3.

2. **Detector simulation + digitization (Fatras)** — `fatras_w_digitization_signal_background_v_1_0.py`
   Runs the ACTS Fatras fast simulation on the `GenericDetector` (with material
   interactions enabled), produces simulated hits, and applies the geometric
   digitization defined by `generic-digi-geometric-config.json` (pixel/strip
   segmentations, charge smearing, thresholds).

3. **Coordinate conversion** — `digitize_hits.py`
   Walks the digitization output, decodes each measurement's `geometry_id` into
   `volume / layer / module`, and converts local cluster coordinates
   `(local0, local1)` to global `(x, y, z)` using ACTS's
   `DigitizationCoordinatesConverter`. Results are written next to each input as
   `*-measurements_global_xyz.csv`.

4. **TrackML-like post-processing** — `full_generation_pipeline.ipynb`
   Merges measurements, particles, and truth Fatras hits into the canonical
   TrackML triplet of `event{N}-hits.csv`, `event{N}-particles.csv`, and
   `event{N}-truth.csv`. Per-hit weights are computed from a piecewise pT weight
   (`w_pT`: 0.2 below 0.5 GeV, ramping linearly to 1.0 at 3 GeV) combined with an
   order-along-track weight (1.0 for endpoints, 0.7 for the next-to-endpoints,
   0.4 for interior hits), then normalized per event. Each particle also gets an
   `nhits` count.

The notebook orchestrates all four steps and tars the output directory
for easy export.

## Repository contents

| File | Purpose |
| --- | --- |
| `Dockerfile` | Ubuntu 22.04 image with ROOT 6.30, HepMC3 3.2.6, Pythia 8.311, ACTS 41.1.0 (with Python bindings, Fatras, Pythia8, ROOT examples) and JupyterLab |
| `docker-compose.yml` | One-command launcher that exposes JupyterLab on port 8000 and mounts `./data` |
| `requirements.txt` | Python packages used inside the container (numpy, pandas, uproot, awkward, torch, scikit-learn, hdbscan, vector, wandb, …) |
| `pythia_signal_background_v_1_0.py` | Pythia 8 event generation for signal and background |
| `fatras_w_digitization_signal_background_v_1_0.py` | Fatras simulation + digitization |
| `digitize_hits.py` | Local → global coordinate conversion for digitized measurements |
| `generic-digi-geometric-config.json` | Per-volume/layer digitization geometry (pixel/strip segmentation, thickness, charge smearing) |
| `full_generation_pipeline.ipynb` | Top-level driver notebook that runs the full chain and packages the output |

## Installation

```bash
git clone <this-repo-url> hits-gen
cd hits-gen
docker compose up --build
```

When the container is running, open <http://localhost:8000> in your browser to
reach JupyterLab. Generated data is written under `./data/` on the host because
the compose file mounts `./data` into `/app/data` inside the container.

## Usage

Open `full_generation_pipeline.ipynb` in JupyterLab and run the cells top to
bottom. Each stage logs to its own file (`output_events.log`,
`output_detector.log`, `output_digitization.log`, `output_tml_dataset.log`) so
the notebook itself stays clean.

You can also run the stages directly from a shell inside the container:

```bash
# 1. Generate Pythia events (signal + background)
python pythia_signal_background_v_1_0.py

# 2. Run Fatras + digitization
python fatras_w_digitization_signal_background_v_1_0.py

# 3. Convert local → global coordinates for all measurement files
python digitize_hits.py /app/data/ttH_p0/csv \
    /app/acts-41.1.0/Examples/Configs/generic-digi-geometric-config.json
```

The `digitize_hits.py` script takes two positional arguments: the dataset root
directory (containing `signal/` and `background/` subfolders, each with a
`digitization/` directory) and the path to the digitization config JSON.

### Output layout

After a full run, `data/ttH_p0/` contains, for each of `signal` and `background`:

```
data/ttH_p0/
├── csv/
│   ├── signal/
│   │   ├── event{N}-particles.csv
│   │   ├── event{N}-fatras_hits.csv
│   │   ├── digitization/
│   │   │   ├── event{N}-measurements.csv
│   │   │   └── event{N}-measurements_global_xyz.csv
│   │   └── tml_dataset/
│   │       ├── event{N}-hits.csv
│   │       ├── event{N}-particles.csv
│   │       └── event{N}-truth.csv
│   └── background/  (same structure)
├── root/            # ROOT counterparts for particles, vertices, hits, measurements
└── fatras/          # Fatras-internal ROOT outputs
```

The contents of `tml_dataset/` follow the TrackML schema (`hit_id`, `x`, `y`,
`z`, `volume_id`, `layer_id`, `module_id` for hits; `particle_id`, vertex and
momentum components, charge, `pT`, `nhits`, `w_pT` for particles;
`hit_id`, `particle_id`, true position/momentum, and a normalized `weight` for
truth).

## Configuration tips

- **Number of events** is set in `pythia_signal_background_v_1_0.py` (the
  `events=` argument to `generate_ttH_signal` / `generate_ttbar_background`)
  and in `fatras_w_digitization_signal_background_v_1_0.py` (`Sequencer(events=...)`).
  Both default to 20 000 — set them to a much smaller number (e.g. 100) for a
  first sanity run.
- **Pile-up** is currently disabled (`npileup=0`); raise it in the Pythia script
  to overlay minimum-bias events.
- **Magnetic field** is hard-coded to a 2T solenoid; change the
  `acts.ConstantBField` line in the Fatras script to use a different field map.
- **Detector geometry** uses ACTS's `GenericDetector`. The matching digitization
  config is `generic-digi-geometric-config.json` shipped at the repository root
  (a copy of the ACTS example file). Replacing the detector requires a matching
  digitization JSON.
- **Random seed** is fixed to `42` in both the Pythia and Fatras scripts so runs
  are reproducible — change the seed (or remove it) to get statistically
  independent samples.

## Citation

If you use this pipeline or any dataset generated with it, please cite the
accompanying paper:

```bibtex
@article{caron2025hits,
  title  = {Hits to Higgs: Hit-Level Higgs Classification from Raw LHC
            Detector Data Using Higgsformer},
  author = {Caron, Sascha and Moskvitina, Polina and
            Ruiz de Austri, Roberto and Shalugin, Eugene},
  journal = {arXiv preprint arXiv:2508.19190},
  year   = {2025},
  eprint = {2508.19190},
  archivePrefix = {arXiv},
  primaryClass  = {hep-ph},
  url    = {https://arxiv.org/abs/2508.19190}
}
```

## Author

Eugene Shalugin — Radboud University Nijmegen (`eugene.shalugin@ru.nl`).
