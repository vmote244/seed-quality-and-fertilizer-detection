# Seed Quality and Fertilizer Detection System

Python desktop app that classifies seed quality from images using a CNN (`model.h5` and `config.json`) and recommends suitable fertilizers from soil and crop inputs (`crop_Model1.joblib` and `label_encoders.joblib`).

## Setup and Run
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install tensorflow keras matplotlib numpy pillow opencv-python tkvideo scikit-learn==1.7.2 joblib pandas
\(env:OPENBLAS_NUM_THREADS=1; \)env:OMP_NUM_THREADS=1; .\.venv\Scripts\python.exe gui_main.py
```
