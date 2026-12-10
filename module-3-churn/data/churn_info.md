# Telco Customer Churn. Описание данных

Источник: [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn). Тип и пропуски указаны после числового преобразования TotalCharges.

| Поле | Тип | Назначение | Пропуски |
|---|---|---|---:|
| customerID | object | Идентификатор | 0 |
| gender | object | Пол | 0 |
| SeniorCitizen | int64 | Бинарный признак старшего возраста | 0 |
| Partner | object | Наличие партнёра | 0 |
| Dependents | object | Наличие иждивенцев | 0 |
| tenure | int64 | Стаж в месяцах | 0 |
| PhoneService | object | Телефонная связь | 0 |
| MultipleLines | object | Несколько линий | 0 |
| InternetService | object | Вид интернета | 0 |
| OnlineSecurity | object | Онлайн-защита | 0 |
| OnlineBackup | object | Резервное копирование | 0 |
| DeviceProtection | object | Защита устройств | 0 |
| TechSupport | object | Техническая поддержка | 0 |
| StreamingTV | object | Потоковое ТВ | 0 |
| StreamingMovies | object | Потоковое кино | 0 |
| Contract | object | Тип договора | 0 |
| PaperlessBilling | object | Электронный счёт | 0 |
| PaymentMethod | object | Способ оплаты | 0 |
| MonthlyCharges | float64 | Месячная плата | 0 |
| TotalCharges | float64 | Общая плата | 11 |
| Churn | object | Факт ухода | 0 |
