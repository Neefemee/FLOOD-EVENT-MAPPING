# FLOOD-EVENT-MAPPING
Multi-temporal Sentinel-1 SAR imagery and terrain slope

Multi-temporal Sentinel-1 SAR flood extent mapping comparing classical image processing, a pixel-wise Decision Tree baseline, and a modified LightUNet (with and without DEM-derived terrain slope) on the Kuro-Siwo dataset.

Authors: Haniyeh Dousti · Favour Fatuase Oluwapelumi
Course Context: ITU — Advanced Topics in Image Analysis (Flood Mapping)

Scope & Research Questions

This project maps observed flood extents from pre-flood and flood-date radar imagery (rather than forecasting future flood events):

Detect: Segment three classes — Dry land (0), Permanent water (1), and Flood (2) — while ignoring invalid pixels.
Compare: Evaluate classical thresholding, a pixel-wise Decision Tree, and spatial LightUNet segmentation.
Test: Determine whether adding DEM-derived terrain slope improves segmentation performance.

Dataset & Event-Based Split

Source: Kuro-Siwo dataset (1 GRD shard, 224 × 224 patches, 10 m SAR grid spacing, 3 acquisition dates, VV/VH polarizations).
Quality Control: 6,000 initial patches → 2,705 patches after excluding 3,246 dominant-event patches and 49 invalid DEM patches.
Split (zero geographic overlap):
Train: 1,936 patches (9 flood events, 71.6%)
Validation: 379 patches (2 flood events, 14.0%)
Test: 390 patches (5 flood events, 14.4%)
Class Distribution: Dry land (88.9%), Permanent water (6.5%), Flood (4.6%).

Methodology Branches

Classical Image Processing: Spatial speckle filtering (Median 5×5 selected on validation) + Dual Otsu thresholding, plus separate edge diagnostics (Sobel, Laplacian, Canny).
Machine Learning Baseline: Decision Tree trained on 5,808,000 sampled pixels (max depth = 5, Gini impurity, seed = 42) using 8 normalized SAR channels.
Deep Learning (Modified LightUNet): 4-level encoder-decoder (~1.93M parameters) with residual encoder blocks and a dilated decoder (dec3), trained with 0.5 Cross-Entropy + 0.5 Soft Dice, AdamW (lr = 1e-4), cosine annealing, AMP, batch size 8, 8 epochs, and train-only flips/90° rotations.

Feature Engineering

6 SAR channels: Flood VV/VH, Pre-flood 1 VV/VH, Pre-flood 2 VV/VH (linear backscatter in final models)
2 change channels: ΔVV = Flood VV − Pre1 VV, ΔVH = Flood VH − Pre1 VH
Optional 9th channel: DEM-derived slope (gradient magnitude in degrees)
Normalization: z = clip((x − μtrain) / (σtrain + 10⁻⁶), −5, +5)

Quantitative Results (Test Set: 390 Patches, 5 Unseen Events)

Model	Accuracy	Dry IoU	Water IoU	Flood IoU	Flood F1	Precision	Recall
Decision Tree	91.61%	95.31%	47.27%	56.07%	71.85%	93.38%	58.39%
LightUNet (SAR-only)	92.80%	93.74%	57.03%	65.01%	78.79%	93.01%	68.35%
LightUNet + slope	90.98%	94.15%	48.54%	52.31%	68.69%	93.99%	54.12%
Classical binary reference: Median 5×5 + Dual Otsu — 42.05% Flood IoU, 59.20% F1 (VV-valid pixels; mask equivalence not verified).
Slope ablation: Adding terrain slope reduced Flood IoU by −12.70 pp (hypotheses: flat-terrain separation, DEM noise, or event shift).

Limitations & Future Work

Limitations: Single GRD shard, 2 validation events, single run per variant, and speckle-filtering impact on U-Net inputs not yet evaluated.
Future Work: Expand across more events and seeds, test smoothed DEM / HAND features, align valid masks across baselines, and run a U-Net filtering ablation.

Key References

Bountos et al. (2024). Kuro Siwo. NeurIPS Datasets and Benchmarks.
Torres et al. (2012). GMES Sentinel-1 mission. Remote Sensing of Environment.
Breiman et al. (1984). Classification and Regression Trees.
Ronneberger et al. (2015). U-Net. MICCAI.
He et al. (2016). Deep residual learning. CVPR.
Yu & Koltun (2016). Multi-scale context aggregation by dilated convolutions. ICLR.
Milletari et al. (2016). V-Net. 3DV.
Loshchilov & Hutter (2019). Decoupled weight decay regularization. ICLR.
Otsu, N. (1979). IEEE TSMC; Canny, J. (1986). IEEE TPAMI.
