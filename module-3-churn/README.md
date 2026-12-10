# Модуль 3. Customer Churn: ансамблевые методы

**Автор:** Горбунов Владислав Викторович, АСОиУбз-23-1  
**Дата сдачи:** 15.12.2026  
**Датасет:** Telco Customer Churn

## Цель работы

Предсказать отток клиентов и сравнить четыре ансамбля на одних и тех же данных. Для LightGBM подбираем параметры через Optuna и разбираем результаты с помощью SHAP. Полный отчёт находится в [ноутбуке](notebook.ipynb).

## Результаты моделей

Метрики рассчитаны на 1 409 отложенных клиентах.

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.7729 | 0.5584 | 0.6898 | 0.6172 | 0.8402 |
| XGBoost | 0.7580 | 0.5312 | 0.7513 | 0.6224 | 0.8355 |
| LightGBM | 0.7573 | 0.5304 | 0.7460 | 0.6200 | 0.8374 |
| CatBoost | 0.7523 | 0.5230 | 0.7594 | 0.6194 | 0.8394 |
| **LightGBM (Optuna)** | 0.7445 | 0.5120 | 0.7968 | 0.6234 | **0.8467** |

Наибольший ROC-AUC показал **LightGBM (Optuna)**: **0.8467**. Для подбора параметров проведено 30 попыток Optuna.

## Структура модуля

```text
module-3-churn/
├── README.md
├── notebook.ipynb
├── requirements.txt
├── data/
│   ├── churn_info.md
│   └── telco_churn.csv
├── models/
│   ├── best_model.pkl
│   ├── cat_model.pkl
│   ├── feature_cols.json
│   ├── label_encoders.pkl
│   ├── lgbm_model.pkl
│   ├── metrics.json
│   ├── rf_model.pkl
│   ├── scaler.pkl
│   ├── total_charges_median.pkl
│   └── xgb_model.pkl
└── examples/
    ├── confusion_matrix.png
    ├── eda_plots.png
    ├── feature_importance.png
    ├── metrics_table.png
    ├── roc_curves.png
    ├── shap_bar.png
    ├── shap_dependence.png
    ├── shap_summary.png
    └── shap_waterfall.png
```
