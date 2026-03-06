# CV Code Analysis Guide — Reference

A checklist for analyzing computer vision GitHub repositories. Use during
Step 4 of the cv-paper-analyst workflow.

---

## 📁 Repository Structure Checklist

```
✅ What to look for:
- model/         → Core architecture definition
- train.py       → Training entry point
- eval.py        → Evaluation script
- config/        → Hyperparameter configs (yaml/json/py)
- data/          → Dataset loading and augmentation
- utils/         → Loss functions, metrics, helpers
- demo.py        → Quick inference demo
- requirements.txt / environment.yml
```

Red flags:
- ❌ Single monolithic file (>2000 lines) — hard to read/modify
- ❌ No config system — magic numbers everywhere
- ❌ Training code missing — inference only

---

## 🏗️ Model Architecture Inspection

**Key files to read:**
1. Main model file — usually `model/[name].py` or `models/backbone.py`
2. Look for the `forward()` method — this IS the paper's method in code
3. Cross-reference with paper Figure (architecture diagram)

**Questions to answer:**
- Does the code match the paper's architecture diagram?
- Are there undocumented components not mentioned in the paper?
- What are the input/output shapes at each stage?
- Are there any deprecated or experimental branches in the code?

**CV-specific components to check:**
```python
# Backbone
- Pretrained weights loading (ImageNet / CLIP / DINOv2 / SAM?)
- Feature pyramid levels used (P2–P5? P3–P7?)
- Frozen vs. fine-tuned layers

# Neck / FPN
- Feature fusion strategy (add, concat, attention?)
- Scale handling

# Head
- Anchor-based vs anchor-free
- Classification + regression branches
- Auxiliary losses

# Attention / Transformer blocks
- Number of heads, embedding dim
- Position encoding type (learned, sinusoidal, RoPE?)
- Cross-attention vs self-attention
```

---

## ⚙️ Training Pipeline Inspection

**Key things to check:**

### Loss Functions
```python
# Find loss computation — grep for:
loss = ...
criterion = ...
# Verify: do they match the paper's equation?
# Check: loss weights / balancing between components
```

### Data Augmentation
```python
# Check transforms pipeline
# CV standard: RandomHorizontalFlip, ColorJitter, RandomCrop, Mosaic (YOLO)
# Advanced: MixUp, CutMix, Copy-Paste, Albumentations
# Red flag: augmentation mismatch between train/val
```

### Optimizer & Scheduler
```python
# Optimizer: AdamW (transformers) or SGD (CNNs)?
# LR schedule: cosine annealing, warmup, step decay?
# Weight decay: 0.05 (ViT-style) or 1e-4 (CNN-style)?
# Gradient clipping?
```

---

## 🔑 Common CV Implementation Tricks to Spot

| Trick | What it looks like in code | Impact |
|-------|---------------------------|--------|
| EMA (Exponential Moving Average) | `ema_model.update()` | +0.5–2% mAP |
| Test-Time Augmentation | Multiple forward passes + ensemble | +1–3% |
| Label Smoothing | `smooth_bce_pos/neg` params | regularization |
| Stochastic Depth | `drop_path_rate` in config | regularization |
| Layer-wise LR decay | `layer_decay` in optimizer | transformer training |
| Gradient Checkpointing | `use_checkpoint=True` | memory saving |
| Mixed Precision | `autocast()`, `scaler.step()` | speed + memory |
| Sync BN | `SyncBatchNorm.convert_sync_batchnorm` | multi-GPU |

---

## 🚨 Reproducibility Checklist

Before concluding code analysis, verify:

```
□ Can you find the exact config used for main paper results?
□ Are pretrained weights available for download?
□ Does the README show commands to reproduce Table 1?
□ Is the random seed set for reproducibility?
□ Are there known issues in the GitHub Issues tab?
□ Does the code handle edge cases (empty GT boxes, etc.)?
□ Is evaluation protocol identical to paper?
```

---

## 📊 Performance vs Paper Gap Analysis

Common reasons code results differ from paper:
1. Different pretrained backbone weights
2. Training duration (epochs, batch size, effective batch size)
3. Data augmentation differences
4. Evaluation protocol subtleties (e.g., multi-scale test)
5. Framework version differences (mmdet vs. detectron2 vs. custom)

Always check GitHub Issues for "cannot reproduce" reports.
