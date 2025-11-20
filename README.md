# 3D Reconstruction from a Single 2D Image (DIP + Depth)

This small academic Streamlit project demonstrates how to combine classical
digital image processing (DIP) with a pre-trained monocular depth model to
produce a simple 3D reconstruction (point cloud) from a single RGB image.

Features:
- Upload a single image
- Preprocessing: resize, Gaussian denoise, CLAHE
- Depth estimation using a lightweight Hugging Face DPT model (with MiDaS-small torch.hub fallback)
- Depth post-processing: median, bilateral, morphological closing
- Simple depth-to-pointcloud conversion using a pinhole camera model
- Visualization using Plotly in Streamlit

Run:

1. Create a virtual environment (recommended) and install dependencies:

   # Windows PowerShell
   python -m venv dip-venv; .\dip-venv\Scripts\Activate.ps1; python -m pip install -r requirements.txt

2. Start the Streamlit app:

   streamlit run app.py

Notes:
- The Hugging Face depth weights will be downloaded the first time you run the app (internet required). Set `DEPTH_BACKEND=torchhub` if you would rather use the original MiDaS_small loader.
- Both depth backends are CPU-friendly; choose the MiDaS fallback on systems where installing `transformers` is not desired.
- Override the Hugging Face model identifier via `HF_DEPTH_MODEL_ID` (defaults to `Intel/dpt-hybrid-midas`).

Academic/explanatory notes are included in docstrings of the Python modules.
