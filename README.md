# UNSUP_Seg_STEGO (S validation failed - help wanted)

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.segmentation` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **fail**, seed repeats 0/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

> **Status: S validation failed.** In our short first-pass check this model did not converge, or did not beat
> the trivial reference below. The code and the result are published so that the attempt is visible; this is
> not yet a working reference implementation.

## What failed

- Verdict: **fail** - not above the reference
- val mIoU (19 clusters, Hungarian-matched): **0.0509** (reference: 0.0926)
- Training loss, first 10 % -> last 10 % of steps: 0.06059 -> 0.02623
- Our setup is a small, simplified benchmark with a fixed budget and no tuning (see the docstring of the
  script in `code/`), so the cause may be our simplification rather than the method.

## Help wanted: making it converge

Have you trained this model successfully, or can you see what our setup is missing? We would be glad to hear
from you. Please open an **issue** or a **pull request** with:

- the settings (learning rate, schedule, batch size, number of steps) or code changes that made it converge,
- the data you used and the result you obtained,
- any known pitfalls of the method.

Contributions that reach a pass will be credited in this README.

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI-STEP 96x320, frozen ImageNet ResNet-18 features |
| Verdict | **fail** - not above the reference |
| Metric | val mIoU (19 clusters, Hungarian-matched) = **0.0509** (reference: chance / trivial baseline = 0.0926) |
| Training loss, first 10 % → last 10 % | 0.06059 → 0.02623 |
| Compute | 0.009 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 0/4 pass |

![training loss](results/curve.png)

## Notes

STEGO (Hamilton et al. 2022): frozen backbone, segmentation head (1x1 conv, 64-d) trained with the correspondence-distillation loss on feature correlations - self pairs (b 0.2), kNN pairs (b 0.2, top-7 neighbour frames) and random pairs (b 0.4), weights 1 / 1 / 1; Workshop: ImageNet ResNet-18 replaces DINO ViT, no CRF; 5027 train / 2981 val frames; reference = k-means on the frozen features; 3000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b11.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b11.py --model stego
python - <<'EOF'
import json; print(json.load(open("runs/unsb_stego/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
