# Анализ RFSD — промежуточная аттестация 2

Университет Иннополис · курс «Инженер-архитектор в сфере искусственного интеллекта».

Репозиторий: https://github.com/saharidze/rfsd-innopolis-attestation

## Что сделано

Проанализирована выборка из [Russian Financial Statements Database (RFSD)](https://github.com/irlcode/RFSD) — открытой базы годовых неконсолидированных отчётностей российских фирм (2011–2025).

По требованиям задания:

- до анализа сокращены данные до **20 колонок** и **1000 строк**;
- загрузка через **частичное чтение parquet** (row groups на Hugging Face), без скачивания всего файла ~545 MB за 2024 год;
- описательная статистика, гистограммы, матрица корреляции, scatter plot;
- графики на **matplotlib / seaborn** с заголовками, подписями осей, легендой и сеткой;
- интерпретация под каждым блоком и итоговые выводы.

## Данные

| Параметр | Значение |
|---|---|
| Источник | [`irlspbru/RFSD`](https://huggingface.co/datasets/irlspbru/RFSD) на Hugging Face |
| Год | 2024 |
| Фильтр | `filed=1` и заполненная выручка (`PL_revenue`) |
| Размер выборки | 1000 × 20 |
| Кэш | [`data/rfsd_sample_1000x20.csv`](data/rfsd_sample_1000x20.csv) |

Колонки (после переименования по `descriptive_names_dict.csv`):

`year`, `region`, `age`, `filed`, `simplified`, `outlier`, `okved`,  
`B_noncurrent_assets`, `B_current_assets`, `B_accounts_receivable`, `B_cash_equivalents`,  
`B_total_equity`, `B_assets`, `B_liab`,  
`PL_gross_profit`, `PL_revenue`, `PL_cost_of_sales`, `PL_profit_from_sales`,  
`PL_before_tax`, `PL_net_profit`.

Финансовые величины — в **тысячах рублей**, как в исходных формах.

## Как воспроизвести

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# опционально: удалить data/*.csv, чтобы ноутбук заново выгрузил выборку с HF
jupyter notebook rfsd_analysis.ipynb
```

Ноутбук сам подхватит кэш из `data/`, если файл уже есть.

## Главные находки

1. **`B_assets` ≈ `B_liab` (r ≈ 1)** — балансовое тождество «актив = пассив»; sanity-check качества данных / артикуляции RFSD.
2. **`PL_revenue` и `PL_cost_of_sales` почти детерминированы (|r| ≈ 0.999)**; знак часто отрицательный, потому что строки расходов в сырых формах хранятся со знаком «минус».
3. **Систематические пропуски у упрощённой отчётности:** ~65% пустых `PL_gross_profit` при `simplified=1` — нельзя наивно `dropna` по полному ОФР.
4. **Тяжёлые хвосты выручки/активов** (max/median ≫ 10⁴) при `outlier=0` в выборке — для моделей нужны log / winsorize / robust-методы.

Подробный разбор — в [`rfsd_analysis.ipynb`](rfsd_analysis.ipynb). Картинки также сохранены в [`figures/`](figures/).

## Структура репозитория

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
    └── scatter_corr_pairs.png
```

## Ссылки

- Задание: промежуточная аттестация 2 (анализ данных Pandas/Polars)
- RFSD GitHub: https://github.com/irlcode/RFSD
- RFSD Hugging Face: https://huggingface.co/datasets/irlspbru/RFSD
- Статья: https://doi.org/10.1038/s41597-025-05150-1
