# Порівняння класичних моделей класифікації

## Постановка задачі
Бінарна класифікація наявності ознак серцевого захворювання (`target=1` — позитивний клас) за характеристиками пацієнта.

## Набір даних
`heart_disease.csv` (303 об'єкти, 13 ознак: 5 числових і 8 категоріальних, 6 пропусків у `ca` та `thal`).

## Методика експерименту
- фіксований train/test split (80/20, `stratify=y`, `random_state=42`);
- підбір гіперпараметрів лише на `train`;
- 5-кратна `StratifiedKFold`;
- одноразове фінальне оцінювання на `test`.

## Підготовка даних
`SimpleImputer`, `StandardScaler`, `OneHotEncoder`, `ColumnTransformer`, `Pipeline`.

## Досліджені моделі
Logistic Regression, k-NN, Gaussian Naive Bayes, LDA, QDA, SVM.

## Порівняння за крос-валідацією
| Модель | CV F1 | CV ROC AUC |
|---|---:|---:|
| LogisticRegression | 0.836 | 0.898 |
| SVM | 0.827 | 0.897 |
| k-NN | 0.818 | 0.877 |
| LDA | 0.813 | 0.899 |
| QDA | 0.796 | 0.868 |
| GaussianNB | 0.749 | 0.877 |

## Фінальна модель і test-результат
Обрано **LogisticRegression** за CV F1 (0.836) до відкриття тесту.
Test F1: **0.862**, Test ROC AUC: **0.958**.

## Запуск
Відкрити `notebooks/PR04_Прізвище_Імя.ipynb` у Google Colab і послідовно виконати всі комірки.
