# Implementation of MICCAI 2025 Paper

> **Inter-class separability loss for weakly supervised mutually exclusive multiclass segmentation of brain tumor lesions**  
> *Vivek Dhamale, Vaanathi Sundaresan*

## Subset Run

Due to computational constraints, I have tested the presented approach using a subset of **6 subjects** (4 training, 1 validation, 1 test) from the BraTS 2020 dataset, instead of the full 237 training subjects.

### Results 

| Metric | Subset Run (6 Subjects) | Full Paper Results (237 Subjects) |
| :--- | :---: | :---: |
| **Tumor Core Dice** | 0.665 | 0.766 |
| **Tumor Core IoU** | 0.665 | - |
| **Tumor Core HD95** | 125.18 mm | 55.09 mm |
| **Edema Dice** | **0.730** | **0.745** |

### Observations and Samples

- Despite using only 6 subjects (representing just ~1.6% of the original training data), the obtained Edema Dice score **0.730**, which is pretty close to what authors obtained **0.745** using 237 subjects. This shows that the proposed **Binary-Guided Structural Prior** requires less data to successfully learn and localize the macroscopic edema structure without any pixel-level supervision. I believe this is largely because of the contrastive pretraining.

- Very low performance on tumor core indicates 6 subjects is not enough to learn the detailed tumor structures.

samples:

**Edema Prediction (Slice 75):**
![Edema](multi_cam_project/agg_eval_record/multiclass_eval/images/BraTS20_Training_006_flair_75_edema.png)

**Tumor Core Prediction (Slice 75):**
![Tumor Core](multi_cam_project/agg_eval_record/multiclass_eval/images/BraTS20_Training_006_flair_75_core.png)


**Edema Prediction (Slice 104):**
![Edema](multi_cam_project/agg_eval_record/multiclass_eval/images/BraTS20_Training_006_flair_104_edema.png)

**Tumor Core Prediction (Slice 104):**
![Tumor Core](multi_cam_project/agg_eval_record/multiclass_eval/images/BraTS20_Training_006_flair_104_core.png)
