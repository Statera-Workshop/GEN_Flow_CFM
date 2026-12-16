# GEN_Flow_CFM

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36, 64 px |
| Verdict | **pass** - converged |
| Metric | FD = **2.1674** (reference: chance / trivial baseline = 584.4215) |
| Training loss, first 10 % → last 10 % | 0.1245 → 0.09185 |
| Compute | 1.326 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)
![samples](results/samples.png)

## Notes

steps 20000/20000, FD curve [3.4, 2.8, 2.5, 2.2]

## Method and Workshop deviations

See the docstring at the top of `code/gen.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/gen.py --model cfm
python - <<'EOF'
import json; print(json.load(open("runs/gen_cfm/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
