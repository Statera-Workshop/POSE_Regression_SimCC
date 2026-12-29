# POSE_Regression_SimCC

**PAI-SG Phase 11 `SimCC` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| SimCC | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.999 | 5 / 5 |

## Method

x and y as two 1D classification problems. Reference: the mean pose; minimum = reference + 0.20.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Li et al., SimCC: A simple coordinate classification perspective for human pose estimation, ECCV 2022

## Results

Data: SYNTHETIC articulated figures: 13 joints drawn as coloured limbs on a textured background with distractors, 128x96, one figure per image; 1,024 fixed test images. No human images.

Value: PCK@0.1 (joint within 10 % of the figure height).

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `po_simcc` | 0.999 | 0.613 | 0.812 | 0.993 -> 0.079 | pass |
| 778 | `po_simcc_s778` | 1.000 | 0.612 | 0.812 | 0.969 -> 0.078 | pass |
| 779 | `po_simcc_s779` | 0.999 | 0.613 | 0.813 | 0.990 -> 0.080 | pass |
| 780 | `po_simcc_s780` | 1.000 | 0.612 | 0.812 | 0.953 -> 0.079 | pass |
| 781 | `po_simcc_s781` | 0.999 | 0.614 | 0.814 | 0.942 -> 0.078 | pass |

All 5 finished seeds: mean 0.999, range 0.999 - 1.000 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 1348813 |
| bs | 32 |
| train_min | 1.1 |
| pck_005 | 0.9977 |
| mean_pose_pck | 0.6125 |
| peak_vram_gb | 0.38 |

</details>

Synthetic figures only: this says nothing about accuracy on real people (COCO, MPII, Human3.6M).

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `po_simcc_model.pth` (5.4 MB), SHA-256 `e435e5f3e918a98e33e6c4d3addac9aaac52260c7969608f811b196dd25962d0`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose.py --model simcc --name po_simcc
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
