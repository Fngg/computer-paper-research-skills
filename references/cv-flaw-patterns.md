# CV Paper Flaw Patterns — Reference Guide

A catalog of common failure modes in computer vision papers. Use during Step 5
of the cv-paper-analyst workflow.

---

## 🧪 Experimental Flaws

### Benchmark Gaming
- Only evaluated on "easy" splits (e.g., COCO val but not test-dev)
- Cherry-picked metrics (e.g., reports AP50 but not AP, or only AP75)
- Dataset-specific tuning not generalized (model tuned on test distribution)
- No cross-dataset evaluation (trained and tested on same domain)

### Baseline Unfairness
- Compared against outdated SOTA (>1 year old)
- Different training budgets (e.g., 2x more epochs or data augmentation)
- Missing key concurrent/recent work in comparison
- Reproduced baselines underperform their reported numbers

### Ablation Weaknesses
- Ablations done on smaller/easier dataset, not the main benchmark
- Incomplete ablation (key components not isolated)
- No ablation on training strategy or data augmentation
- Single seed results (no variance reported)

---

## 📐 Methodological Flaws

### Complexity & Efficiency
- High FLOPs / parameter count not justified by performance gain
- "Real-time" claims only valid on high-end GPUs (A100, V100)
- Memory requirements impractical for deployment
- Inference speed measured without proper warm-up or batching

### Generalization Issues
- Works on clean datasets but no robustness evaluation (corruptions, occlusions)
- Sensitive to image resolution changes
- Domain gap not addressed (synthetic → real, day → night, etc.)
- Only evaluated on single modality (RGB only, no depth/thermal/LiDAR)

### Architectural Issues
- Architecture over-engineered for marginal gains
- Many task-specific hyperparameters requiring manual tuning
- Not end-to-end trainable (multi-stage pipeline with frozen components)
- Backbone-dependent (only works well with specific pretrained backbones)

---

## 📝 Writing & Claim Flaws

### Overstated Claims
- "State-of-the-art" without comparing to very recent work
- "Lightweight" / "efficient" without FLOPs comparison
- "Generalizable" without multi-domain experiments
- "Simple" design that's actually complex to implement

### Missing Analysis
- No failure case analysis
- No qualitative visualizations for negative examples
- Computational cost of training not reported
- No discussion of when/why the method fails

---

## 💻 Code-Level Flaws

### Reproducibility
- Training script missing or broken
- Hardcoded paths, dataset-specific logic
- Missing pretrained weights or download links
- Requirements.txt missing or version conflicts

### Implementation Gaps
- Paper describes trick X but code implements different version
- Inference-only release (can't reproduce training)
- Data preprocessing inconsistencies vs. paper description
- No multi-GPU / distributed training support

### Engineering Quality
- No config system (magic numbers scattered in code)
- Memory leaks in data loading
- No gradient checkpointing for large models
- Evaluation script doesn't match paper's evaluation protocol

---

## 🎯 CV Task-Specific Patterns

### Object Detection
- Anchor design heavily tuned for specific dataset aspect ratios
- NMS threshold sensitivity not analyzed
- No evaluation on small object performance

### Segmentation
- Only pixel-level metrics, no boundary quality evaluation
- Panoptic/instance/semantic conflation in claims

### 3D Vision / NeRF / Gaussian Splatting
- Scene-specific optimization, not generalizable
- Evaluation only on bounded/indoor scenes
- Training time impractical (hours per scene)

### Video Understanding
- Short-clip only (no long-video evaluation)
- Optical flow as input (adds heavy dependency)
- Temporal modeling ablation missing
