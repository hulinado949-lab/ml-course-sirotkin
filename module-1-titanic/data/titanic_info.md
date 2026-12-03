# Описание датасета Titanic

**Источник:** [Kaggle: Titanic — Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

## Файлы
- `train.csv` — обучающая выборка (891 строка, 12 столбцов, включает целевую `Survived`)
- `test.csv` — тестовая выборка соревнования (418 строк, 11 столбцов, без `Survived`)
- `gender_submission.csv` — пример формата отправки предсказаний (418 строк)

## Описание признаков
| Столбец | Тип | Описание |
|---|---|---|
| `PassengerId` | int64 | Уникальный идентификатор пассажира |
| `Survived` | int64 | Целевая переменная (0 — не выжил, 1 — выжил) |
| `Pclass` | int64 | Класс билета (1 — первый, 2 — второй, 3 — третий) |
| `Name` | object | Имя пассажира (содержит титул) |
| `Sex` | object | Пол (`male` / `female`) |
| `Age` | float64 | Возраст в годах (~19.9% пропусков в train) |
| `SibSp` | int64 | Количество братьев/сестёр/супругов на борту |
| `Parch` | int64 | Количество родителей/детей на борту |
| `Ticket` | object | Номер билета |
| `Fare` | float64 | Стоимость билета |
| `Cabin` | object | Номер каюты (~77.1% пропусков в train) |
| `Embarked` | object | Порт посадки (`C` — Cherbourg, `Q` — Queenstown, `S` — Southampton; 2 пропуска) |
