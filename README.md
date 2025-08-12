# Context-Aware Trajectory Prediction & Collision Detection (NAS‑Optimized LSTM)

**Master Thesis — University of Skövde**  
**Period:** Mar–May 2024

A case study using NAS‑optimized, context‑aware LSTM for cyclist‑vehicle collision detection at urban roundabouts. Developed a deep‑learning pipeline to predict vehicle trajectories and assess collision risk with **Neural Architecture Search (NAS)** for LSTM, and benchmarks against **Decision Tree** and **Random Forest** baselines using spatial, temporal, and interaction features. Explainability with **SHAP** and **LIME**. Results show improved F1 and recall over rule‑based and ensemble models, supporting safer ADAS in privacy‑critical traffic scenarios.

## 🔎 Problem
Predict near‑future trajectories and proactively flag **cyclist–vehicle collision risk** at roundabouts by combining
context (road geometry, traffic density, temporal patterns) with interaction features (proximity, relative speed/heading).

## 🧰 Tech & Skills
Python • TensorFlow/Keras • LSTM • Neural Architecture Search (NAS/keras‑tuner) • Random Forest • Decision Tree •
SHAP • LIME • Feature Engineering • scikit‑learn • pandas • matplotlib

## 📦 Repository Structure
```
context-aware-trajectory-prediction/
├─ notebooks/
│  └─ DT&RF_+_NAS_Optimized_LSTM.ipynb        # end‑to‑end notebook: cleaning → features → DT/RF → NAS‑LSTM → explainability
├─ docs/
│  └─ DT&RF_+_NAS_Optimized_LSTM.pdf       # thesis/appendix or PDF export (optional)
├─ data/
│  └─ README.md             # where to get data; keep small samples only
├─ models/
│  └─ README.md             # checkpoints go here (not committed)
├─ requirements.txt
├─ .gitignore
├─ LICENSE
└─ README.md
```

## 🚀 Quickstart
```bash
# 1) Create env
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate

# 2) Install deps
pip install -r requirements.txt

# 3) Launch Jupyter
jupyter notebook
# Open notebooks/DT&RF_+_NAS_Optimized_LSTM.ipynb
```

## 🗂 Data
- Input: per‑frame tracks (ID, Time, X, Y, Speed, Type, Estimated) for vehicles & cyclists at a roundabout
- Include a **small sample** only; for full data, provide a download link or instructions in `data/README.md`.

## 🧪 Experiments
- **Classical baselines:** Decision Tree & Random Forest on engineered features (θ_norm, Δθ, TTC, proximity, etc.).
- **Deep model:** Context‑aware LSTM; architecture tuned with **keras‑tuner** (NAS).
- **Metrics:** F1, Recall, Precision, ROC‑AUC; confusion matrix.
- **Explainability:** **SHAP** & **LIME** for feature attributions.

## 📈 Example Results (placeholder — replace with your real numbers)
| Model                 | F1  | Recall | Precision |
|----------------------|-----|--------|-----------|
| Rule‑based (baseline) | 0.61 | 0.55   | 0.69      |
| Decision Tree         | 0.77 | 0.82   | 0.73      |
| Random Forest         | 0.93 | 0.93   | 0.93      |
| NAS‑Optimized LSTM    | **0.95** | **0.96** | **0.94** |

> Update the table with the exact metrics from your runs.

## 🔐 Ethics & Privacy
No raw PII committed. Share only synthetic or de‑identified samples. Use `data/README.md` to point to the source.

## 📄 License
MIT — see [LICENSE](LICENSE).
