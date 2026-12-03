# Описание датасета Telco Customer Churn

**Источник:** [Kaggle: Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) / IBM Sample Data Sets

## Файлы
- `telco_churn.csv` — полный датасет (7043 строки, 21 столбец)

## Основные характеристики
- **Задача:** бинарная классификация — предсказание оттока клиента (`Churn`: `Yes` / `No`)
- **Баланс классов:** `No` — 5174 (73.46%), `Yes` — 1869 (26.54%)
- **Группы признаков:**
  - **Демографические (4):** `gender`, `SeniorCitizen`, `Partner`, `Dependents`
  - **Подключённые услуги (9):** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
  - **Параметры контракта и биллинга (6):** `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
  - **Служебные и целевая:** `customerID`, `Churn`
- **Особенности:** столбец `TotalCharges` хранится как строка с пробелами у новых клиентов (`tenure == 0`, 11 пропусков после приведения к числу)
