[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001103-blue)](https://doi.org/10.82901/nemar.nm001103)

# Whole body gait kinematics in patients with bilateral and chronic unilateral vestibulopathy

## Overview (Kinematics-Only Conversion)

This NEMAR BIDS Motion release is a **kinematics-only conversion** of the Zenodo v4 dataset *"Whole body gait kinematics in patients with bilateral and chronic unilateral vestibulopathy"* (https://zenodo.org/records/14236617, DOI: `10.5281/zenodo.14236617`, Version 4, CC-BY-4.0; accompanying Grouvel et al., *Scientific Reports*, 2024, https://doi.org/10.1038/s41598-024-62335-1).

It contains **293 full-body optical motion-capture recordings from 30 participants** (`sub-BV01`–`sub-BV10`: 10 bilateral vestibulopathy; `sub-UV01`–`sub-UV10`: 10 chronic unilateral vestibulopathy; `sub-HS01`–`sub-HS10`: 10 healthy controls). All recordings are sampled at **100 Hz** with a Qualisys Track Manager system (`SamplingFrequency` 100.0 in every `*_motion.json`). There are no session levels: no `ses-*` directories are present, and each participant's recordings sit directly under `sub-*/motion/`.

Recordings by task: 86 slow gait, 89 comfortable gait, 88 fast gait, and 30 static calibration (293 in total).

### Per-recording channel counts

Every `*_channels.tsv` lists the motion channels of one recording. Each row is one channel: `POS` rows are 3D marker coordinates in `m` (x, y, z per marker), and `JNTANG` rows are joint angles in `deg`. The channel count depends on the trial, and the four counts found in the tree are:

| Channel count | Recordings | Trials | Tracked points (`TrackedPointsCount`) | `POS` channels | `JNTANG` channels |
|---|---|---|---|---|---|
| 324 | 1 | static calibration (`sub-BV09_task-static_run-01`) | 108 | 255 | 69 |
| 339 | 20 | 6 comfortable, 6 fast, 6 slow gait; 2 static | 113 | 267 (gait and static) | 72 |
| 342 | 36 | 9 gait (3 each slow, comfortable, fast; `POS` 255, `JNTANG` 87); 27 static (`POS` 270, `JNTANG` 72) | 114 | 255 (gait) / 270 (static) | 87 (gait) / 72 (static) |
| 360 | 236 | 77 slow, 80 comfortable, 79 fast gait | 120 | 270 | 90 |

The counts sum to 293 recordings (1 + 20 + 36 + 236). `POS` channel counts are 3 × the number of marker positions. The `TrackedPointsCount` value in each `*_motion.json` is the number of tracked points recorded for that trial, and it ranges from 108 to 120 across the dataset.

## Scope and Omitted Upstream Material

Only the optical kinematics channels — 3D marker positions (`POS`, converted from `mm` to SI `m`) and joint angles (`JNTANG`, in `deg`) — from `c3d.zip` are included in this BIDS Motion tree. The following upstream Zenodo v4 material is **omitted** from this conversion and remains available at `10.5281/zenodo.14236617`:
- **Force-plate ground-reaction forces and moments** (analog force-plate channels stored inside the upstream `.c3d` files).
- **Upstream PDF documentation** (`Dataset Description_v4.pdf`).

## Ethics

All study participants were over 18 years of age and provided their written informed consent. The study was designed and conducted in accordance with the guidelines of the Declaration of Helsinki and was approved by the Cantonal Commission for Research Ethics of Geneva (NAC 11-080 CCER 11–219).

## Conversion Notes

- Source `.c3d` files from `c3d.zip` were converted to BIDS Motion (`*_motion.tsv`, `*_channels.tsv`, `*_motion.json`, and, for gait trials only, `*_events.tsv`), converting marker 3D coordinates from `mm` to SI `m` (`POS`) and preserving joint kinematics (`JNTANG`) in `deg`.
- `*_events.tsv` (gait cycle Foot Strike / Foot Off events) is present for the 257 gait recordings (88 fast, 86 slow, 83 comfortable). The 30 static calibration recordings and 6 comfortable-gait recordings (`sub-BV03` run-01, `sub-HS01` run-02, `sub-HS02` run-02, `sub-HS05` run-01, `sub-HS06` run-01, `sub-HS09` run-01) have no `*_events.tsv`.
- Occluded/missing frames (`NaN` or negative C3D residual) are encoded as `n/a` (`MissingValues` in every `*_motion.json`).

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: kinematics-only conversion scope, omitted upstream material, ethics, conversion notes, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: CC-BY-4.0 license text (official NEMAR publication text).
- `participants.tsv` / `participants.json`: participant ID, clinical group, sex, age, body mass, height, and BMI for all 30 participants.
- `events.json`: column definitions for the gait event files (`onset`, `duration`, `trial_type`, `side`).
- `.bidsignore`, `.gitignore`: ignore rules; both list `.nemar/`.
- `.nemar/metadata.json`: NEMAR platform metadata.
- `.github/workflows/`: repository CI workflows (`bids-validation.yml`, `pr-merge.yml`, `version-check.yml`).
- `sub-*/motion/` (30 participant folders): per recording, `*_motion.tsv` (293), `*_motion.json` (293), `*_channels.tsv` (293), and `*_events.tsv` (257, gait recordings only). The static calibration recordings have no `*_events.tsv`.
