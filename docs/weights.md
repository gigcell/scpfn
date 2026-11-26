# Model weights: every checkpoint of the paper

All files are in the [shared folder](https://drive.google.com/drive/folders/1M9AsuWcLO44-3SyZVAFYf_KJtj7s6QoM?usp=sharing),
with the licence texts. The three models for use on your own data ([README](../README.md#model-weights)) are in its top
level; every other checkpoint is in `paper_checkpoints/`. Place downloaded files in `weights/`. Updates count optimizer
steps of four tasks (CellPFN) or of 16 cellular tasks plus four replay tasks (continued training of TabICLv2 and Kumo).

**CellPFN** (BSD-3-Clause)

| File | Paper id | Training | Gene–gene operator | Parameters | Role in the paper |
|---|---|---|---|---:|---|
| `cellpfn.safetensors` | G1v2p | baseline prior to 80k updates, cellular prior to 96k | full | 12,329,889 | **CellPFN, the reference model** (top level) |
| `cellpfn_no_operator.safetensors` | C1v2p | as the reference, without the operator | none | 11,925,345 | prior effect (cellular arm) |
| `cellpfn_baseline_prior.safetensors` | C0 | baseline prior to 96k updates, without the operator | none | 11,925,345 | prior effect (baseline arm) |
| `cellpfn_parent_80k.safetensors` | R10K | baseline prior to 80k updates | none | 11,925,345 | common parent of the 96k models |
| `cellpfn_diagonal_operator.safetensors` | D1v2p | as the reference, diagonal operator | diagonal | 12,329,889 | operator ablation |
| `cellpfn_88k.safetensors` | G1v2p_088000 | the reference at 88k updates | full | 12,329,889 | training trajectory |
| `cellpfn_80k_operator_fork.safetensors` | G1v2p_080000 | the parent with the zero-initialized operator (update 80k) | full | 12,329,889 | operator check |
| `cellpfn_100k.safetensors` | GS1_100000 | the reference + 4k updates on the same task stream | full | 12,329,889 | control of the 100k comparisons |
| `cellpfn_100k_celltype_donor.safetensors` | GL1_100000 | the reference + 4k updates of cell-type and donor-identity tasks | full | 12,329,889 | task mixture |
| `cellpfn_ablation_study_observation.safetensors` | ablation run 1 | the reference + 4k updates, study-wise gene absence and detection | full | 12,329,889 | prior ablation |
| `cellpfn_ablation_large_studies.safetensors` | ablation run 2 | the reference + 4k updates, 16–256 donors in 4–32 studies | full | 12,329,889 | prior ablation |
| `cellpfn_ablation_wide_panels.safetensors` | ablation run 3 | the reference + 4k updates, 24,576 added genes | full | 12,329,889 | prior ablation |
| `cellpfn_ablation_combined.safetensors` | ablation run 4 | the reference + 4k updates, the three ablations together | full | 12,329,889 | prior ablation |
| `cellpfn_technical_noise.safetensors` | C1v2pT | C1v2p + 4k updates with the calibrated technical-noise stack | none | 11,925,345 | technical-noise ablation |
| `cellpfn_technical_noise_control.safetensors` | C1v2pS | C1v2p + 4k updates without it | none | 11,925,345 | its control |

Training states with optimizer moments, to rerun a single stage (optional): `state_R10K_080000.pt`,
`state_G1v2p_096000.pt`, `state_C1v2p_096000.pt`.

**Released tabular foundation models after continued training on the cellular prior**

| File | Paper id | Base model | Training | Licence |
|---|---|---|---|---|
| `tabiclv2_cellular_prior.ckpt` | c2b40k | TabICLv2 (`tabicl-classifier-v2-20260212`) | 2,500 updates | BSD-3-Clause (top level) |
| `kumo_l_cellular_prior.pt` | k2b_l40k | Kumo-Tabular large v1.0 | 2,500 updates | OpenMDW-1.1 (top level) |
| `kumo_s_<arm>_u625.pt`, `kumo_s_<arm>_u2500.pt` | Kumo-S family | Kumo-Tabular small v1.0 | 625 or 2,500 updates | OpenMDW-1.1 |

Kumo-S arms (625 and 2,500 updates each): `s42`, `s43`, `s44` (all cellular tasks, three task draws); `l` (cell-type and
donor-identity tasks only); `d` (difficulty-matched tasks); `g` (generic synthetic tables only); `a43`, `a44` (ambient
RNA in the prior); `db43`, `db44` (doublets); `nl43`, `nl44` (5′ bias and FFPE decay).
