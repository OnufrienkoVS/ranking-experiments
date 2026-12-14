# Ранжирование объявлений в поисковой выдаче

Задача - поднять в топ-10 объявления, которые покупатель откроет или по которым свяжется с продавцом. В метрике NDCG@10 вес открытия равен 1, контакта - 3.

В [ноутбуке](avito_ranking.ipynb) сравниваются сортировка по `pctr`, модели CatBoost и их ансамбль с признаками RuBERT и без них. На последнем дне train лучший результат показал ансамбль без RuBERT - **0,29677 NDCG@10**.

## Запуск

1. Положите рядом с ноутбуком и `pack_submission.py` файлы `train.csv.gz`, `test.csv.gz` и `sample_submission.csv`. Вместо архивов подойдут распакованные CSV.
2. В папке проекта установите зависимости и запустите JupyterLab. Проверено на Python 3.13.

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyterlab avito_ranking.ipynb
   ```

3. В JupyterLab выберите **Run All Cells**. Для первой загрузки [RuBERT-tiny2](https://huggingface.co/cointegrated/rubert-tiny2) нужен интернет. При наличии CUDA эмбеддинги рассчитываются на GPU, иначе на CPU.

## Результат

Ноутбук сохранит прогнозы в `submission.csv` и автоматически упакует их.
