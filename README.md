# Эпидемиологический мониторинг COVID-19 по метаданным рентгенограмм

Итоговый проект по дисциплине «Инфраструктура Big Data». Аналитическая витрина строится на метаданных [COVID-19 Chest X-Ray Dataset](https://github.com/ieee8023/covid-chestxray-dataset) (файл `metadata.csv`) средствами PySpark: качество данных, очистка, пять SQL-запросов, UDF, сохранение в Parquet и четыре графика.

Снимки из репозитория не скачиваются. Для задания достаточно таблицы метаданных. Это подборка опубликованных случаев, а не популяционный регистр: доля COVID-19 в ней завышена устройством датасета.

## Состав

```
analysis_gavrilov.ipynb       решение с комментариями и результатами запуска
presentation.pptx    три слайда: архитектура, статистики, графики и выводы
README.md            эта инструкция
requirements.txt     зависимости Python
data/metadata.csv    снимок metadata.csv из репозитория датасета
```

## Требования

- Python 3.9+
- Java 11 или 17 (`java -version`). На macOS с Homebrew: `brew install openjdk@17`
- около 2 ГБ свободной памяти на локальную Spark-сессию

## Запуск локально

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# macOS Homebrew, если java не находится автоматически
export JAVA_HOME="$(brew --prefix openjdk@17)"
export PATH="$JAVA_HOME/bin:$PATH"

python -m nbconvert --to notebook --execute analysis_gavrilov.ipynb --inplace --ExecutePreprocessor.timeout=600
```

Ноутбук сам выставляет `JAVA_HOME`, если по пути `/opt/homebrew/opt/openjdk@17` лежит JDK, и поднимает Spark в `local[*]`. Файл `analysis_gavrilov.ipynb` можно открыть в Jupyter или в IDE и выполнить ячейки вручную. Команды выше запускаются из корня проекта: ноутбук читает `data/metadata.csv` относительно текущего каталога.

Перед запуском имеет смысл указать каталог кэша matplotlib, если домашний каталог недоступен на запись:

```bash
export MPLCONFIGDIR="$(pwd)/output/mpl"
```

Файл `presentation.pptx` лежит в корне проекта.

## Запуск в Google Colab

Готовый ноутбук в Colab: https://colab.research.google.com/drive/15OKRNCNjlVBsMRR8rQQ2P-go1VLxScT3?usp=sharing

1. Установите PySpark: `!pip install pyspark`.
2. Загрузите `data/metadata.csv` рядом с ноутбуком (или поправьте `DATA_PATH` в первой ячейке загрузки).
3. Выполните все ячейки сверху вниз. Java в Colab уже есть. Графики строятся из `toPandas()`.

## Что считается в ноутбуке

1. Сессия Spark и проверка базовых операций.
2. Пропуски по всем полям, аномалии возраста, пола, сдвига `offset` и дат.
3. Унификация диагнозов и возрастные группы через UDF, медианное заполнение возраста и мода пола внутри диагноза. Дата исследования не заполняется: подстановка исказила бы временной ряд.
4. Пять SQL-запросов к витрине `studies`: диагнозы, пол, топ-3 возраста оконной функцией, временные периоды, проекции.
5. Фильтр рентгеновских проекций и запись Parquet.
6. Круговая диаграмма диагнозов, столбчатая диаграмма возрастных групп, временной тренд, тепловая карта «диагноз × проекция».
