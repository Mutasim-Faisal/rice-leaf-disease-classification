# rice-leaf-disease-classification
"Rice leaf disease classification using ResNet50 + attention (BanglaRiceLeaf)"

Classification of five rice leaf conditions (BLB, BLS, Healthy, Leaf Blast,
Sheath Blight) from the BanglaRiceLeaf dataset, and a controlled study of
whether attention modules (SE, channel, spatial, CBAM, MHSA) improve strong
CNN baselines.

## Team
- Md. Mutasim Faisal (2021-1-60-004)
- Jotey Das (2021-1-60-069)
- Mushfika Alam Ema (2022-3-60-100)

## Repository contents
- `notebooks/` : Task 1 (EDA), Task 2 (baselines + CBAM), Task 3 (final model, ablation, explainability)
- `reports/`   : final report and presentation
- `results/`   : metrics, confusion matrices, Grad-CAM / LIME / SHAP figures
- `models/`    : trained model weights (download link below)

## Main results
- Final model: tuned ResNet50 (no attention)
- Test accuracy 99.84%, macro-F1 99.87% (609 test images)
- Attention modules gave no reliable gain on the pretrained ResNet50.

## Model weights
Download link: https://drive.google.com/file/d/19nWWa6UUNn79g3ZXcpaZi-NKV5fhitcy/view?usp=sharing

## How to run
Open the notebooks in Google Colab, mount Google Drive, and run the cells in order.
