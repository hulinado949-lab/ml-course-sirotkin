# 📉 Module 3 — Customer Churn: ансамблевые методы

**Автор:** Сироткин Вячеслав Владимирович, АСОиУбз-23-2  
**Дата:** 2026-12-03  

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время обучения |
|---|---|---|---|---|---|---|
| Random Forest | 0.7615 | 0.5357 | 0.7620 | 0.6291 | 0.8404 | 0.228 с |
| XGBoost | 0.7580 | 0.5310 | 0.7567 | 0.6240 | 0.8397 | 0.174 с |
| LightGBM (baseline) | 0.7573 | 0.5304 | 0.7460 | 0.6200 | 0.8374 | **0.090 с** |
| CatBoost | 0.7608 | 0.5341 | 0.7754 | **0.6325** | 0.8423 | 0.747 с |
| Stacking (бонус) | **0.7991** | **0.6358** | 0.5695 | 0.6008 | 0.8430 | 5.604 с |
| **LightGBM (Optuna, 30 trials)** | 0.7424 | 0.5093 | **0.8021** | 0.6231 | **0.8472** | — |

**Лучшая модель по ROC-AUC:** `LightGBM (Optuna)` (**ROC-AUC = 0.8472**, 5-fold CV ROC-AUC = **0.8495**)

## 🚀 Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/hulinado949-lab/ml-course-sirotkin/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт из 14 разделов (включая Optuna и SHAP)
- `data/` — `telco_churn.csv` и `churn_info.md`
- `models/` — `rf_model.pkl`, `xgb_model.pkl`, `lgbm_model.pkl`, `cat_model.pkl`, `stacking_model.pkl`, `best_model.pkl`, `scaler.pkl`, `label_encoders.pkl`, `feature_cols.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `roc_curves.png`, `feature_importance.png`, `shap_summary.png`, `shap_bar.png`, `shap_waterfall.png`, `shap_dependence.png`)
- `requirements.txt` — зависимости модуля
