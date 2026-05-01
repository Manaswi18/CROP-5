# Plant Disease Detector

Local Flask backend + simple frontend for plant disease detection and weather-based risk analysis.

Features:
- Image upload and prediction (uses `backend/model.h5` if present, else deterministic fallback)
- Weather-based risk analysis using Open-Meteo (no API key required)
- Attractive Bootstrap frontend at `frontend/index.html`

Quick start (Windows):

1. Create and activate a virtual environment:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

2. Install backend requirements:

```powershell
pip install -r backend/requirements.txt
```

3. Run the backend:

```powershell
python backend/app.py
```

4. Open `frontend/index.html` in your browser (or serve it with a static server). Use the "Use my location" button or paste coordinates.

Notes:
- To get real high accuracy (90%+) provide a trained Keras model saved as `backend/model.h5` with classes in order: `['Leaf Spot','Rust','Healthy','Powdery Mildew']`.
- If TensorFlow is not installed the backend will still work with a deterministic fallback predictor.
- Weather data is fetched from Open-Meteo (no key).
- Weather data is fetched from Open-Meteo (no key).

See `backend/README_TRAINING.md` for training instructions to produce a high-quality `backend/model.h5`.

If you want, I can: run quick checks, add a sample model, or help prepare training data. Which would you like next?