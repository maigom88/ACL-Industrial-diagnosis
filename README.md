# ACL-Industrial-diagnosis
Reproducibility study of "Automatic Causal Learning for Industrial Fault Diagnosis".  Evaluation of causal and non-causal models on Paderborn dataset (K1-K4 domains) under IID and OOD conditions.  Includes faithful re-implementation, preprocessing (Time Shifting + Losing Weight), Grad-CAM, and t-SNE analysis.

**Reproducibility Study** of causal models for rotating machinery fault diagnosis using the **Paderborn University Dataset**.

## Objective
Faithful reproduction and evaluation of causal and non-causal deep learning models under controlled conditions (same channels, preprocessing, splits, and hyperparameters as the original papers). Special focus on **K4 domain** (OOD - Out Of Distribution).

### Stages
- **Stage 0**: K1 domain (validation)
- **Stage 1**: K2, K3, K4 domains (IID)
- **Stage 2**: Causal learning — Train on K1+K2+K3, Test on K4 (OOD)

## Main Features
- CausalConvNet with Time Shifting + Losing Weight (Wavelet)
- MSDC-LSTM, CIGNN, BaselineCNN
- 60/20/20 IID split
- Grad-CAM at epochs 5, 10, and final
- t-SNE analysis of feature spaces (aligned vs memorized regions)
- Operational context (RPM, torque, force) integration

## How to Reproduce

- 1. Dataset
Download the **Paderborn University Bearing Dataset** and place it as:
```bash
data/paderborn.zip```

- 2. Enviroment
pip install -r requirements.txt

- 3. Run the Notebook
Open ACL_Industrial_Diagnosis.ipynb in Jupyter / Google Colab / VS Code.
Important:

Update the DATASET_ZIP path in the first cells according to your setup.
The notebook is designed to work both in Colab (with Drive) and locally.

Project Structure

ACL_Industrial_Diagnosis.ipynb → Main evaluation notebook
requirements.txt → Python dependencies
results/ → Output folder for models and figures

Citation / Reference
This repository is part of the survey:
"Automatic Causal Learning for Industrial Fault Diagnosis: A Comprehensive Study"

- 4. requirements
torch>=2.0.0
torchvision
torchaudio
torch-geometric
numpy
pandas
scikit-learn
matplotlib
seaborn
scipy
PyWavelets
EMD-signal
lingam
statsmodels
joblib
tqdm

- 5 .gitignore 
__pycache__/
*.pyc
*.pyo
*.pkl
*.zip
data/
results/checkpoints/
.DS_Store
content/
drive/

- 6 # Dataset Instructions

1. Download the Paderborn dataset from the official source.
2. Place the file `paderborn.zip` inside the `data/` folder.
3. The notebook will automatically extract it to `Paderborn_Dataset/`.
