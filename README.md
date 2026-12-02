# Обнаружение аномалий в финансовых транзакциях

## Задача
Сравнить 5 методов обнаружения подозрительных транзакций (статистический, ансамблевый, плотностной, кластерный и нейросетевой), supervised-эталон (Random Forest), а также методы baseline на открытых обезличенных данных.

## Данные
Основной: [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud). Скачать `creditcard.csv` в папку `data/`.

## Запуск
```bash
pip install -r requirements.txt
jupyter notebook anomaly_detection.ipynb   # или загрузить в Google Colab
```
Настройки собраны в классе `Config` (первая ячейка). Полный прогон занимает около 1–1,5 часа.

## Структура
```
├── anomaly_detection.ipynb   # весь пайплайн
├── requirements.txt
├── data/                     # creditcard.csv (не коммитить)
└── results/                  # metrics_*.csv, tuning.csv, ablation.csv, графики
```