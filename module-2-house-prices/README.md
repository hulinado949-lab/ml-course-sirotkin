# 🏠 Module 2 — House Prices: предобработка данных и регрессия

**Автор:** Сироткин Вячеслав Владимирович, АСОиУбз-23-2  
**Дата:** 2026-12-03  

## 📊 Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) | MAE ($) | Время обучения |
|---|---|---|---|---|---|---|
| Linear Regression | 0.2099 | 0.1826 | 0.7387 | \$38 055 | \$30 765 | 0.045 с |
| Ridge (`alpha=200.0`) | 0.1349 | 0.0964 | 0.8921 | \$23 289 | \$16 668 | 3.976 с |
| **Lasso (`alpha=0.003`)** | **0.1236** | **0.0839** | **0.9093** | \$20 017 | **\$14 246** | 0.307 с |
| ElasticNet | 0.1241 | 0.0842 | 0.9086 | **\$19 973** | \$14 271 | 0.449 с |
| XGBoost (бонус) | 0.1272 | 0.0852 | 0.9041 | \$21 253 | \$14 857 | 0.657 с |

**Лучшая модель по R²:** `Lasso` (**R² = 0.9093**, отобрала **99** значимых признаков из **227**)

## 🚀 Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/hulinado949-lab/ml-course-sirotkin/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
```

## 📁 Структура
- `notebook.ipynb` — полный отчёт из 14 разделов
- `data/` — датасеты (`train.csv`, `test.csv`) и `house_prices_info.md`
- `models/` — обученные модели (`lr_model.pkl`, `ridge_model.pkl`, `lasso_model.pkl`, `enet_model.pkl`, `xgb_model.pkl`, `best_model.pkl`), `scaler.pkl`, `feature_cols.json`, `default_values.json`, `metrics.json`
- `examples/` — графики (`eda_plots.png`, `predictions_scatter.png`, `residuals.png`, `feature_importance.png`)
- `requirements.txt` — зависимости модуля
