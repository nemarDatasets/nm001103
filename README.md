# Whole body gait kinematics in patients with bilateral and chronic unilateral vestibulopathy

## Overview (Kinematics-Only Conversion)

This NEMAR BIDS Motion release is a **kinematics-only conversion** of the Zenodo v4 dataset *"Whole body gait kinematics in patients with bilateral and chronic unilateral vestibulopathy"* (https://zenodo.org/records/14236617, DOI: `10.5281/zenodo.14236617`, Version 4, CC-BY-4.0; accompanying Grouvel et al., *Scientific Reports*, 2024, https://doi.org/10.1038/s41598-024-62335-1).

It contains **293 full-body optical motion-capture trials across 30 participants** (10 bilateral vestibulopathy, 10 chronic unilateral vestibulopathy, and 10 healthy controls) recorded at 100 Hz with a Qualisys Track Manager system (0.3651 hours total across slow, comfortable, fast gait, and static calibration trials; 108–120 tracked kinematic points per trial).

## Scope and Omitted Upstream Material

Only the optical kinematics channels — 3D marker positions (`POS`, converted from `mm` to SI `m`) and joint angles (`JNTANG`, in `deg`) — from `c3d.zip` are included in this BIDS Motion tree. The following upstream Zenodo v4 material is **omitted** from this conversion and remains available at `10.5281/zenodo.14236617`:
- **Force-plate ground-reaction forces and moments** (analog force-plate channels stored inside the upstream `.c3d` files).
- **Upstream PDF documentation** (`Dataset Description_v4.pdf`).

## Ethics

All study participants were over 18 years of age and provided their written informed consent. The study was designed and conducted in accordance with the guidelines of the Declaration of Helsinki and was approved by the Cantonal Commission for Research Ethics of Geneva (NAC 11-080 CCER 11–219).

## Conversion Notes

- Source `.c3d` files from `c3d.zip` were converted to BIDS Motion (`*_motion.tsv`, `*_channels.tsv`, `*_motion.json`, `*_events.tsv`), converting marker 3D coordinates from `mm` to SI `m` (`POS`) and preserving joint kinematics (`JNTANG`) in `deg`.
- Occluded/missing frames (`NaN` or negative C3D residual) are encoded as `n/a`.

## File layout

- `dataset_description.json`: BIDS dataset metadata, source citation, license, and ethics approval.
- `README.md`: kinematics-only conversion scope, omitted upstream material, ethics, conversion notes, and file layout.
- `CHANGES`: release version history.
- `LICENSE`: CC-BY-4.0 license text.
- `participants.tsv` / `participants.json`: demographics and clinical group metadata for all 30 participants.
- `events.json`: gait event definitions.
- `sub-*/motion/`: 293 motion-capture trial files (`*_motion.tsv`, `*_motion.json`, `*_channels.tsv`, `*_events.tsv`).
