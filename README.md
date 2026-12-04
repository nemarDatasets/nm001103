# Whole body gait kinematics in patients with bilateral and chronic unilateral vestibulopathy

Source repository: https://zenodo.org/records/14236617 (DOI: 10.5281/zenodo.14236617).
Associated publication: Grouvel et al., Scientific Reports (2024), DOI: 10.1038/s41598-024-62335-1.

This BIDS Motion dataset contains 293 full-body optical motion-capture trials across 30 participants (bilateral vestibulopathy, chronic unilateral vestibulopathy, and healthy controls) recorded at 100 Hz with a Qualisys Track Manager system (0.3651 hours total across slow, comfortable, fast gait, and static calibration trials).

## Ethics
All study participants were over 18 years of age and provided their written informed consent. The study was designed and conducted in accordance with the guidelines of the Declaration of Helsinki and was approved by the Cantonal Commission for Research Ethics of Geneva (NAC 11-080 CCER 11–219).

## Conversion Notes
- Source `.c3d` files from `c3d.zip` were converted to BIDS Motion (`*_motion.tsv`, `*_channels.tsv`, `*_motion.json`, `*_events.tsv`) converting marker 3D coordinates from `mm` to SI `m` (`POS`) and preserving joint kinematics (`JNTANG`) in `deg`.
- Occluded/missing frames (`NaN` or negative C3D residual) are encoded as `n/a`.
