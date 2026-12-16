[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001129-blue)](https://doi.org/10.82901/nemar.nm001129)

# Dataset for "Fixation-related potentials reveal that confusing program code elicits a late frontal positivity"

## Overview

Raw BIDS-EEG conversion (`BIDS 1.10.0`, `DatasetType: raw`, BrainVision `.vhdr`/`.vmrk`/`.eeg` at `500.0 Hz`) of **Dataset for "Fixation-related potentials reveal that confusing program code elicits a late frontal positivity"** (`https://doi.org/10.5281/zenodo.14229849`, Version `1.0.0`, `CC-BY-4.0`), accompanying Bergum, Maurer, Peitek, Bader, Mecklinger, Demberg, Siegmund, & Apel (2026, *Scientific Reports*, `https://doi.org/10.1038/s41598-026-50946-9`).

- **Participants (`24` of `24` deposited subjects):** `24` right-handed programmers (`9` female, `15` male, aged `21`–`45` years; `sub-003` through `sub-106`, matching all `24` included participants in Bergum et al. 2026 after `2` of `26` invited participants were excluded upstream due to hardware malfunctions or excessive EEG artifacts).
- **Recordings and duration:** `24` continuous `500.0 Hz` BrainVision EEG+EOG recordings (`task-aocfrp`, all `24` with `*_events.tsv`), totaling **`20.70607` hours**.

## Experimental paradigm and acquisition

- **Task (`task-aocfrp`):** Across `3` blocks of `24` trials (`72` Java code snippets per participant: `36` containing an *atom of confusion* and `36` semantically equivalent clean snippets), participants read each snippet at their own pace (`3`–`30 s`), reported the program output (`R`), and rated perceived difficulty while EEG and Tobii Pro Spectrum (`1,200 Hz`) eye-tracking were recorded.
- **EEG acquisition (`500.0 Hz`, Saarland University, `50 Hz` mains):** Continuous EEG was recorded using a `16`-bit **Brain Products BrainAmp DC** amplifier (`0.016`–`250 Hz` hardware bandpass filter) from `28` scalp `EEG` electrodes (`Fp1`–`O2`, `A2`; International `10-20` system, online reference at left mastoid, ground at `AFz`) and `4` bipolar `EOG` electrodes (`VEOGP`, `VEOGM`, `HEOGP`, `HEOGM`).
- **Header anonymization and repository scope:** The free-text `[Comment]` amplifier/impedance block in the `24` `.vhdr` files was replaced with a one-line note during BIDS packaging while preserving the channel table, `.vmrk` markers, and raw `.eeg` samples unchanged. All `24` BrainVision EEG recordings from Zenodo `10.5281/zenodo.14229849` are converted here; eye-tracking tables, behavioral CSVs, stimulus snippets, and analysis scripts remain at the upstream Zenodo record and GitHub repository (`https://github.com/brains-on-upstream source (10.5281/zenodo.14229849, not bundled here)

## Citation, licence, and ethics (`2026-12-06`)

- **Source dataset (`SourceDatasets`):** Bergum et al. (2026). *Dataset for "Fixation-related potentials reveal that confusing program code elicits a late frontal positivity"* (`v1.0.0`). Zenodo, `https://doi.org/10.5281/zenodo.14229849`.
- **Associated publication:** Bergum et al. (2026, *Scientific Reports*, `https://doi.org/10.1038/s41598-026-50946-9`).
- **Licence:** `CC-BY-4.0` (Creative Commons Attribution 4.0 International; see `LICENSE`).
- **Ethics approvals (`EthicsApprovals`):** `"Our study was approved by the ethics committee of the Faculty of Human and Business Sciences at Saarland University. The experiment was conducted according to the relevant guidelines and regulations provided by the ethical review board."` (verbatim from Bergum et al., 2026, `https://doi.org/10.1038/s41598-026-50946-9`).
