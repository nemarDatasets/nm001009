[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001009-blue)](https://doi.org/10.82901/nemar.nm001009)

# Data of Cerebral cortex activation and functional connectivity during low-load resistance training with blood flow restriction: An fNIRS study

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds the block-averaged haemodynamic response of one participant for one condition (Homer HRF text export).

The public Figshare release (`doi:10.6084/m9.figshare.25560594.v1`, version 1) provides data for **23 participant folders** (`sub-01` through `sub-04` and `sub-06` through `sub-24`; `sub-05` is not included in the public Figshare v1 archive), whereas the associated paper (`doi:10.1371/journal.pone.0303983`) describes 24 enrolled study participants. This BIDS deposit directly converts all 23 participants present in the public Figshare v1 release.

The figshare record describes its content as "raw fNIRS data of 23 subjects, and R code for visualization, as well as raw data to do statistical tests in JASP". The per-participant text files are nevertheless Homer HRF exports of about 17 s per condition, not continuous recordings. Acquisition per the paper (`doi:10.1371/journal.pone.0303983`): "The NIRx-Sport2 (continuous wave) with wavelengths 760 and 850 nm was used to record changes in cortical HbO at a sampling rate of 10.2 Hz. This system has 8 light sources and 7 detectors, which form 22 channels".

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- **Subjects:** 23 participants (`sub-01..sub-04`, `sub-06..sub-24`; `sub-05` absent from public Figshare v1 source; 24 enrolled in the companion study).
- **Sessions:** 0 BIDS sessions.
- **Recordings:** 92 SNIRF files (4 runs per participant: `task-nirs_run-01` through `task-nirs_run-04`, corresponding to conditions `11`, `12`, `13`, `14`; total duration 0.4371 h).
- **Sampling rate:** 10.2041 Hz across all 92 SNIRF recordings (`17.105 s` averaged response per recording; `channels.tsv` labels the unit `M`, mol/L; the source export does not state a unit and values are of order `1e-6`).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the events file marks the stimulus onset inside the averaged window as stored in the source.
- Upstream file names carry a participant number followed by initials (for example `<nn><initials>.txt`); only the number is used here (`sub-<nn>`).

## Conversion
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Citation and contact
Binbin Jia. "Data of Cerebral cortex activation and functional connectivity during low-load resistance training with blood flow restriction: An fNIRS study". https://figshare.com/articles/dataset/_b_Data_of_b_b_Cerebral_cortex_activation_and_functional_connectivity_during_low-load_resistance_training_with_blood_flow_restriction_An_fNIRS_study_b_/25560594/1. This deposit is a signal-identical BIDS conversion of that release.

## Source and licence
- Source record: https://figshare.com/articles/dataset/_b_Data_of_b_b_Cerebral_cortex_activation_and_functional_connectivity_during_low-load_resistance_training_with_blood_flow_restriction_An_fNIRS_study_b_/25560594/1 (`doi:10.6084/m9.figshare.25560594.v1`, version 1), licence CC-BY-4.0.
- Record creators: Binbin Jia.
- Associated paper(s): https://doi.org/10.1371/journal.pone.0303983

## Ethics
Written informed consent was obtained from all participants before the study, and ethical approval for this experiment was granted by the Ethics Committee of Wuhan Sports University (Approval No. 2023050). (`europepmc:PMC11115316` / `doi:10.1371/journal.pone.0303983`)

## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- HbO and HbR are in `/nirs/data1`, ordered by source-detector pair. HbT is in a second data block of the same file (`/nirs/data2`) with the same time vector, because MNE-Python has no channel type for it and reads `/nirs/data1` only. No value was changed.
- Optode positions are not given by the source and are stored as NaN in the SNIRF probe.
- All 92 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.

## Channels
- Channels per recording: 66 across all 92 SNIRF recordings (`22 NIRSCWHBO + 22 NIRSCWHBR + 22 MISC` for HbT; 2,024 `NIRSCWHBO`, 2,024 `NIRSCWHBR`, and 2,024 `MISC` channel entries across the 92 recordings).

## Licence and ethics status
- Licence recorded for this deposit: CC-BY-4.0 (see `LICENSE`).
- Ethics approvals recorded in `dataset_description.json`: Written informed consent was obtained from all participants before the study, and ethical approval for this experiment was granted by the Ethics Committee of Wuhan Sports University (Approval No. 2023050). (`europepmc:PMC11115316` / `doi:10.1371/journal.pone.0303983`).

## Directory layout
```text
.bidsignore
.gitattributes
.github/
  workflows/
.gitignore
.nemar/
  metadata.json
CHANGES
LICENSE
README
dataset_description.json
participants.json
participants.tsv
derivatives/
  neuralreport/
    README.md
    dataset_description.json
    report.html
    summary.json
sub-01..sub-04/, sub-06..sub-24/ (23 participants; sub-05 absent in upstream release)
  nirs/
    sub-*_coordsystem.json
    sub-*_optodes.tsv
    sub-*_task-nirs_run-01..04_channels.tsv
    sub-*_task-nirs_run-01..04_events.json
    sub-*_task-nirs_run-01..04_events.tsv
    sub-*_task-nirs_run-01..04_nirs.json
    sub-*_task-nirs_run-01..04_nirs.snirf
```

## At a glance
- 23 participant(s) (`sub-01..sub-04`, `sub-06..sub-24`); 0 session(s); 92 SNIRF recording(s); task(s): `nirs`; sampling 10.2041 Hz; 66 channels per recording (22 `NIRSCWHBO`, 22 `NIRSCWHBR`, 22 `MISC` HbT; conversion is signal-identical; details in `## Conversion` above).
