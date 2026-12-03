# Описание датасета House Prices — Advanced Regression Techniques

**Источник:** [Kaggle: House Prices — Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques) (Ames Housing Dataset, Dean De Cock)

## Файлы
- `train.csv` — обучающая выборка (1460 строк, 81 столбец, включает `SalePrice`)
- `test.csv` — тестовая выборка соревнования (1459 строк, 80 столбцов, без `SalePrice`)

## Основные характеристики
- **Задача:** регрессия — прогнозирование цены продажи жилого дома (`SalePrice`, USD)
- **Признаков:** 79 (36 числовых, 43 категориальных: 23 порядковых и 20 номинальных) + `Id`
- **Ключевые признаки:**
  - `OverallQual` — оценка общего качества материалов и отделки (1–10)
  - `GrLivArea` — надземная жилая площадь (кв. футы)
  - `TotalBsmtSF`, `1stFlrSF`, `2ndFlrSF` — площади подвала и этажей
  - `YearBuilt`, `YearRemodAdd`, `YrSold` — годы постройки, ремонта и продажи
  - `GarageCars`, `GarageArea` — вместимость и площадь гаража
  - `Neighborhood` — район города Эймс (штат Айова)
  - `ExterQual`, `KitchenQual`, `BsmtQual` — порядковые оценки качества
- **Особенности:** смысловые пропуски (отсутствие гаража/подвала/бассейна), случайные пропуски (`LotFrontage`), выбросы по `GrLivArea`, правосторонняя асимметрия целевой `SalePrice`
