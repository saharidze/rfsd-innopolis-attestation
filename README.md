# Анализ RFSD — промежуточная аттестация 2

Курс «Инженер-архитектор в сфере ИИ», Университет Иннополис.

Репозиторий: https://github.com/saharidze/rfsd-innopolis-attestation

## Что внутри

Разбор выборки из [RFSD](https://github.com/irlcode/RFSD) — открытой базы годовых отчётностей российских компаний.

По заданию:

- не больше **20 колонок** и **1000 строк**;
- данные тянутся кусками parquet с Hugging Face, без скачивания всего файла (~545 MB за 2024 год);
- описательная статистика, гистограммы, корреляции, точечные диаграммы;
- графики на matplotlib / seaborn с подписями и короткими выводами рядом.

Colab: https://colab.research.google.com/github/saharidze/rfsd-innopolis-attestation/blob/main/rfsd_analysis.ipynb

## Данные

| | |
|---|---|
| Источник | [`irlspbru/RFSD`](https://huggingface.co/datasets/irlspbru/RFSD) |
| Год | 2024 |
| Фильтр | сдали отчёт (`filed=1`) и указали выручку |
| Размер | 1000 × 20 |
| Файл | [`data/rfsd_sample_1000x20.csv`](data/rfsd_sample_1000x20.csv) |

Колонки (после переименования по словарю авторов RFSD):

`year`, `region`, `age`, `filed`, `simplified`, `outlier`, `okved`,  
`B_noncurrent_assets`, `B_current_assets`, `B_accounts_receivable`, `B_cash_equivalents`,  
`B_total_equity`, `B_assets`, `B_liab`,  
`PL_gross_profit`, `PL_revenue`, `PL_cost_of_sales`, `PL_profit_from_sales`,  
`PL_before_tax`, `PL_net_profit`.

Суммы — в тысячах рублей, как в исходных формах.

## Как запустить

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook rfsd_analysis.ipynb
```

Если удалить `data/*.csv`, ноутбук заново соберёт выборку с Hugging Face.

## Главное из анализа

1. Активы и пассивы почти совпадают — баланс сходится, данные выглядят целыми.
2. Выручка и себестоимость почти один в один; в сырых формах расходы часто со знаком минус.
3. У упрощённой отчётности дыры в ОФР (~65% пустой валовой прибыли) — наивный `dropna` сместит выборку.
4. Хвосты выручки огромные, хотя флаг `outlier` здесь молчит — среднее легко перетягивают крупные компании.

Подробности — в [`rfsd_analysis.ipynb`](rfsd_analysis.ipynb), картинки — в [`figures/`](figures/).

## Файлы

```
├── README.md
├── requirements.txt
├── rfsd_analysis.ipynb
├── data/
│   ├── rfsd_sample_1000x20.csv
│   └── rfsd_sample_1000x20.parquet
└── figures/
    ├── histograms.png
    ├── correlation_matrix.png
    ├── scatter_assets_liab.png
    └── scatter_revenue_cost.png
```

## Ссылки

- RFSD: https://github.com/irlcode/RFSD
- Hugging Face: https://huggingface.co/datasets/irlspbru/RFSD
- Статья: https://doi.org/10.1038/s41597-025-05150-1
