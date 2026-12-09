<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/glacier-hic/.github/main/profile/glacier-logo-dark.png">
    <img alt="GLACIER: GPU-accelerated Liquefier And Coupled In-medium Energy-loss Routines" src="https://raw.githubusercontent.com/glacier-hic/.github/main/profile/glacier-logo-light.png" width="560">
  </picture>
</p>

<p align="center"><b>GPU-accelerated X-SCAPE heavy-ion simulations, driven from Python, with the data out in the open.</b></p>

<p align="center">
  <a href="https://glacier-hic.github.io/glacier/"><b>Documentation</b></a> ·
  <a href="https://glacier-hic.github.io/glacier/install/">Install</a> ·
  <a href="https://glacier-hic.github.io/glacier/run/first-event/">Your first event</a> ·
  <a href="https://glacier-hic.github.io/glacier/analysis/">Analyse</a> ·
  <a href="https://github.com/glacier-hic/glacier/blob/main/CHANGELOG.md">Changelog</a> ·
  <a href="https://glacier-hic.github.io/glacier/about/references/">Citing</a>
</p>

GLACIER (GPU-accelerated Liquefier And Coupled In-medium Energy-loss Routines) builds on the
[JETSCAPE](https://github.com/JETSCAPE/JETSCAPE) /
[X-SCAPE](https://github.com/JETSCAPE/X-SCAPE) framework (new feature releases will be included)
with significant improvements: the hydrodynamics and liquefier on the GPU (CUDA, Metal), much
faster particlization, and the production machinery (much of it contributed back to the upcoming
X-SCAPE 3.0 release). It packages tested, pinned combinations of these components and adds GPU
builds, Python bindings of the whole framework, machine-learning integration (a live PyTorch FNO
hydro, training data from the productions), ready-made productions, containers and a Mac wheel,
as well as analysis examples, Rivet integration and documentation including tutorials.

It takes the full multistage simulation (3+1D viscous hydrodynamics, MATTER + LBT jets with the
medium response, Cooper–Frye particlization and hadronization) and makes it fast enough,
scriptable enough and portable enough to produce large event samples, for physics analyses and
as training data for machine-learned surrogates. Up to its release v1.9 this was js-contrib, the
contrib package of X-SCAPE; GLACIER 1.0 is the same stack under one name, one manifest and one
Python API, with output identical to v1.9.

GLACIER is the side that **produces the files**: the simulation, the productions and their
campaigns, and the readers and converters for what they write. The **analyses of those files**
live in their own repository, [glacier-analysis](https://github.com/glacier-hic/glacier-analysis):
the physics analyses (R<sub>AA</sub>, the jet wake, Z+jet, bulk and flow, Pb+Pb), their
notebooks, the ROOT readers and the Rivet analyses, as worked examples of how to use the output.

<p align="center">
  <img alt="A Pb+Pb Z+jet event at t = 3 fm/c: the medium without the jet's deposit, with it, and the wake" src="https://raw.githubusercontent.com/glacier-hic/.github/main/profile/zjet_wake_event1_t3.jpg">
</p>

<p align="center"><i>A Pb+Pb Z+jet event at 5.02 TeV, 3 fm/c after the collision: the medium without the jet's deposit, with it, and the difference, the jet's wake. The Z (white arrow, its muons in green) recoils against the parton shower.</i></p>

| | |
|---|---|
| **GPU acceleration** | MUSIC hydro runs on the GPU: CUDA on NVIDIA cards, Metal on Apple Silicon. Several jobs share one GPU, so a single workstation produces thousands of Au+Au events with jets per hour. [More](https://glacier-hic.github.io/glacier/about/gpu/) |
| **Python and PyTorch** | The whole framework is available in Python: run events, read results as numpy or awkward arrays, write your own modules in Python, and put a live PyTorch FNO in place of the hydro. [More](https://glacier-hic.github.io/glacier/about/python-ml/) |
| **Runs anywhere** | A production container (Docker or Apptainer, NVIDIA GPUs), a native Mac wheel (Metal), a lightweight analysis environment, or a full source build in conda. [Choose your setup](https://glacier-hic.github.io/glacier/install/) |
| **Open data on the OSDF** | Productions are shared on the Open Science Data Federation and can be read without an account, downloaded or opened in place over `osdf://`. [More](https://glacier-hic.github.io/glacier/run/osdf/) |

## What is in the box

```mermaid
flowchart TB
  subgraph engine["Simulation engine (C++)"]
    direction TB
    XS["X-SCAPE<br/>framework"] --- M4G["MUSIC4GPU<br/>CUDA / Metal"]
    XS --- ISS["iSS<br/>Cooper–Frye"]
    XS --- GLB["3D MC-Glauber"]
    XS --- JET["MATTER + LBT<br/>+ liquefier"]
  end
  subgraph py["Python (pyglacier)"]
    direction TB
    CORE["pyglacier core<br/>C++ bindings"] --> JS["pyglacier package<br/>Pythonic layer"]
    JS --> MOD["your Python modules<br/>PyFNOHydro (PyTorch, glacier-contrib)"]
  end
  engine --> CORE
  JS --> PROD["productions<br/>Au+Au · Pb+Pb · Z+jet"]
  PROD --> H5[("HDF5 / ROOT files")]
  H5 --> OSDF[("OSDF<br/>osdf:///fno4hic")]
  H5 --> ANA["analysis<br/>numpy · awkward · FastJet · ROOT"]
  OSDF --> ANA
  H5 --> HM["HepMC3 files<br/>with decay history"]
  OSDF --> HM
  HM --> RIV["Rivet"]
```

The physics behind each box: [The physics](https://glacier-hic.github.io/glacier/about/physics/).
If you use these simulations in a publication, cite the papers in
[Publications and citing](https://glacier-hic.github.io/glacier/about/references/).

## Repositories

| repository | what it holds |
|---|---|
| [glacier](https://github.com/glacier-hic/glacier) | the distribution: the manifest that pins every component, the `pyglacier` package, the productions, the tools, the images and the Mac wheel, the documentation |
| [glacier-contrib](https://github.com/glacier-hic/glacier-contrib) | the contribs: FastHydro, FnoHydro, PyFNOHydro, Visualization (branch `glacier`; `main` is js-contrib v1.9) |
| [glacier-analysis](https://github.com/glacier-hic/glacier-analysis) | the physics analyses, their notebooks, the ROOT readers and the Rivet analyses |
| [X-SCAPE](https://github.com/glacier-hic/X-SCAPE) | GLACIER's X-SCAPE: JETSCAPE/X-SCAPE `contrib` plus the build hook of the Python bindings (branch `glacier`) |
| [MUSIC4GPU](https://github.com/glacier-hic/MUSIC4GPU) | MUSIC, the 3+1D viscous hydrodynamics, on the GPU (CUDA, Metal) |
| [iSS](https://github.com/glacier-hic/iSS), [3dMCGlauber](https://github.com/glacier-hic/3dMCGlauber), [freestream-milne](https://github.com/glacier-hic/freestream-milne) | forks of Chun Shen's codes with the branches GLACIER and X-SCAPE use |

GLACIER 1.0.0, its first release, is being prepared. js-contrib's documentation up to v1.9
stays available, archived, at [jhputschke.github.io/js-contrib](https://jhputschke.github.io/js-contrib/).
