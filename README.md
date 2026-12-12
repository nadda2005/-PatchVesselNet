<p align="center">
  <img src="figures/banner.png" alt="PatchVesselNet: a fundus image, its vessel mask and the DR-suspicion heatmap overlay" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/scikit--image-F7931E" alt="scikit-image">
  <img src="https://img.shields.io/badge/dataset-IDRiD-2F81F7" alt="IDRiD">
  <a href="paper/PatchVesselNet.pdf"><img src="https://img.shields.io/badge/paper-PDF-B31B1B" alt="Paper"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2F5A3F" alt="MIT license"></a>
</p>

<p align="center">
  <b>Where in the retina is the disease?</b><br>
  A patch-wise network that scores every 64×64 region of a fundus photograph for diabetic retinopathy<br>
  and turns those scores into a heatmap, guided by the geometry of the retinal vessels.
</p>

<p align="center">
  <a href="https://nadda2005.github.io/-PatchVesselNet/"><b>🌐 Project page</b></a> ·
  <a href="paper/PatchVesselNet.pdf"><b>📄 Paper (PDF)</b></a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-results">Results</a> ·
  <a href="#-limitations">Limitations</a> ·
  <a href="#%EF%B8%8F-run-it">Run it</a> ·
  <a href="#-citation">Citation</a>
</p>

---

## 📄 The paper

<table>
<tr>
<td width="34%"><a href="paper/PatchVesselNet.pdf"><img src="docs/assets/page1.jpg" alt="First page of the PatchVesselNet paper"></a></td>
<td>

**PatchVesselNet: A Patch-Wise, Vessel-Geometry-Aware Diabetic Retinopathy Suspicion Network With Green-Channel Enhancement, FFT Denoising, and Spatial Heatmap Generation**

Mohamed Shaban, Yasmine Zein, Nada Essam, Ahmed Anter
<br><sub>Egypt-Japan University of Science and Technology (E-JUST) · Benha University · 2026</sub>

> Early DR lesions are small and sparse, so whole-image classifiers miss *where* the disease is. PatchVesselNet scores every 64×64 patch with a CNN whose features are gated by local vessel geometry, fuses them with 220 hand-crafted texture and vessel descriptors, and turns the scores into a DR-suspicion heatmap.

📄 [Read the PDF](paper/PatchVesselNet.pdf) &nbsp;·&nbsp; 🌐 [Project page](https://nadda2005.github.io/-PatchVesselNet/) &nbsp;·&nbsp; 📚 [Cite](#-citation)

</td>
</tr>
</table>

## 🩺 Why patches?

Early diabetic retinopathy shows up as tiny lesions (micro-aneurysms, small haemorrhages, exudates) scattered across a large image. A classifier trained on whole images says *whether* an eye is diseased, but not *where*. PatchVesselNet scores each region on its own, so its output is a map a clinician can look at, not just a yes/no.

<p align="center">
  <img src="figures/heatmap_1.jpg" alt="DR-suspicion heatmap for a test image with moderate diabetic retinopathy" width="100%">
  <br><sub>A test image with moderate diabetic retinopathy (IDRiD_038): original, vessel mask, patch scores and overlay.</sub>
</p>

## 🔬 How it works

<p align="center">
  <img src="figures/preprocess_dr.jpg" alt="Original image, green-channel enhancement and FFT denoising" width="85%">
</p>

1. **Enhance.** The green channel carries most of the vessel and lesion contrast, so it is boosted (`1.5·G − 0.5·R`) and then cleaned with a circular low-pass FFT filter.
2. **Segment the vessels** with a multi-scale Frangi filter, an Otsu threshold and morphological closing.
3. **Cut the image into patches.** Every 512×512 image gives 225 overlapping 64×64 patches (stride 32).
4. **Describe each patch** with 220 hand-crafted features:
   - LBP texture, inside and outside the vessels;
   - GLCM statistics;
   - region statistics;
   - four vessel-structure descriptors: density, branching, mean width and orientation entropy.
5. **Classify each patch** with PatchVesselNet (717 K parameters). A small CNN encodes the patch pixels. A **Vessel Attention Gate** uses the four vessel descriptors to re-weight the CNN features. The hand-crafted features are projected and fused with them before the final score.
6. **Build the heatmap.** The patch scores are averaged back into a pixel-level map of DR suspicion.

<p align="center">
  <img src="docs/assets/architecture.jpg" alt="PatchVesselNet architecture: patch CNN encoder, Vessel Attention Gate, hand-crafted feature projector, fusion head and heatmap" width="100%">
  <br><sub>The architecture, from the paper.</sub>
</p>

<p align="center">
  <img src="figures/vessel_patches.jpg" alt="Vessel segmentation and the patch grid on a fundus image" width="85%">
</p>

## 📊 Results

Data: [IDRiD](https://ieee-dataport.org/open-access/indian-diabetic-retinopathy-image-dataset-idrid), 455 fundus images after loading, as a binary task: no DR (grade 0) vs DR (grades 1–4).
Split: stratified 75 / 15 / 10 (341 / 68 / 46 images). The baselines are fine-tuned from ImageNet weights.

| Model | Trainable params | AUC-ROC | Avg precision | Accuracy | Precision | Recall | F1 |
|:--|--:|:-:|:-:|:-:|:-:|:-:|:-:|
| VGG19 | 104.9 M | **0.988** | **0.996** | 0.783 | **1.000** | 0.697 | 0.821 |
| ResNet-50 | 16.1 M | 0.984 | 0.994 | **0.935** | 0.969 | 0.939 | **0.954** |
| VGG16 | 104.9 M | 0.970 | 0.989 | 0.913 | 0.914 | **0.970** | 0.941 |
| EfficientNet-B0 | 0.33 M | 0.963 | 0.986 | 0.826 | 0.963 | 0.788 | 0.867 |
| **PatchVesselNet** (patch level) | 0.72 M | 0.751 | 0.770 | 0.697 | 0.701 | 0.757 | 0.728 |

Threshold 0.5 for every model.

<p align="center">
  <img src="figures/comparison_roc_pr.png" alt="ROC and precision-recall curves for all five models" width="100%">
</p>

**Reading the table honestly:** as a whole-image classifier, PatchVesselNet is clearly behind the pretrained networks. Its value is the heatmap: it shows where the suspicious regions are, which none of the baselines can. The ablation in the paper shows that each part of the model helps. On validation AUC, removing the Vessel Attention Gate costs 0.041, and removing the hand-crafted features costs 0.068.

<details>
<summary><b>More results: training curves, confusion matrices, a no-DR heatmap</b></summary>
<br>
<p align="center"><img src="figures/patchnet_curves.png" alt="PatchVesselNet training curves" width="85%"></p>
<p align="center"><img src="figures/confusion_matrices.png" alt="Confusion matrices" width="100%"></p>
<p align="center"><img src="figures/heatmap_nodr.jpg" alt="Heatmap for a test image without diabetic retinopathy" width="100%"></p>
<p align="center"><img src="figures/eda_distribution.png" alt="IDRiD grade distribution" width="85%"></p>
</details>

## ⚠️ Limitations

These are visible in the notebook, and they matter for comparing the numbers:

- **The comparison is not like for like.**
  - PatchVesselNet was trained on a subset: 30 images per class (`MAX_IMGS = 30`), so 60 training images. The baselines used all 341.
  - It is scored on patches from 28 test images, while the baselines are scored on all 46 test images.
  - A fair comparison would train it on the full split and aggregate patch scores into one score per image.
- **Weak labels.** Every patch inherits its image's label, so healthy regions of a diseased eye are trained as "DR". Lesion masks, which IDRiD provides for part of the images, would give real patch labels.
- **The vessel mask is not always reliable.** On some images, for example `IDRiD_001`, the Frangi + Otsu mask misses most vessels, and the vessel descriptors suffer with it.
- **Small test set.** With 46 test images (13 without DR), a single image moves accuracy by about 2 points.

## ▶️ Run it

The notebook was written for **Kaggle** and run on a Tesla T4 GPU.

1. Open [`PatchVesselNet.ipynb`](PatchVesselNet.ipynb) on Kaggle and add the IDRiD dataset ([`mariaherrerot/idrid-dataset`](https://www.kaggle.com/datasets/mariaherrerot/idrid-dataset)).
2. Run all cells. The paths at the top of Step 1 point to that dataset; change `IMAGE_DIR` and `LABELS_CSV` to run elsewhere.
3. Set `MAX_IMGS = None` in Step 7 to train PatchVesselNet on the full training split.

Running locally: `pip install -r requirements.txt`, download the dataset, and point the two paths at it.

<details>
<summary><b>Repository contents</b></summary>
<br>

```
PatchVesselNet/
├── PatchVesselNet.ipynb     # the full pipeline, with the outputs of the run reported in the paper
├── paper/PatchVesselNet.pdf # the paper
├── figures/                 # images used in this README (taken from the notebook outputs)
├── docs/                    # the project page (GitHub Pages)
└── requirements.txt
```

The dataset and the trained weights are not included (the VGG checkpoints alone are about 1 GB).
</details>

## 📚 Citation

The method and the paper are joint work. If you use this code, please cite:

```bibtex
@misc{patchvesselnet2026,
  title  = {PatchVesselNet: A Patch-Wise, Vessel-Geometry-Aware Diabetic Retinopathy Suspicion Network
            With Green-Channel Enhancement, FFT Denoising, and Spatial Heatmap Generation},
  author = {Shaban, Mohamed and Zein, Yasmine and Essam, Nada and Anter, Ahmed},
  year   = {2026},
  note   = {Egypt-Japan University of Science and Technology (E-JUST)}
}
```

Dataset: P. Porwal et al., *Indian Diabetic Retinopathy Image Dataset (IDRiD): A Database for Diabetic Retinopathy Screening Research*, Data 3(3):25, 2018.

## 📄 License

The code is under the [MIT](LICENSE) license. The IDRiD images shown in the figures belong to their dataset and follow its own license.
