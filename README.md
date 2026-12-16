# Ранжирование объявлений в поисковой выдаче

Задача - поднять в топ-10 объявления, которые покупатель откроет или по которым свяжется с продавцом. В NDCG@10 вес открытия равен 1, контакта - 3.

В [ноутбуке](avito_ranking.ipynb) CatBoostClassifier и CatBoostRanker оценивают объявления по признакам показа, истории просмотров и контексту выдачи. [DiTy](https://huggingface.co/DiTy/cross-encoder-russian-msmarco) оценивает соответствие заголовка запросу. После стандартизации внутри выдачи две модели CatBoost вместе получают 75% веса, DiTy - 25%.

## Результаты NDCG@10

| Модель | Валидация, день 4 |
|---|---:|
| Ансамбль CatBoost | 0,29677 |
| Ансамбль CatBoost + DiTy | **0,30031** |

Вес DiTy подобран на дне 3.

## Запуск

1. Положите рядом с ноутбуком и `pack_submission.py` файлы `train.csv.gz`, `test.csv.gz` и `sample_submission.csv`. Вместо архивов подойдут распакованные CSV.
2. В папке проекта установите зависимости и запустите JupyterLab. Проверено на Python 3.13.

   ```bash
   python -m pip install -r requirements.txt
   python -m jupyterlab avito_ranking.ipynb
   ```

3. В JupyterLab выберите **Run All Cells**. Для первой загрузки весов DiTy нужен интернет. Если PyTorch поддерживает CUDA, ноутбук использует GPU. На CPU расчёт займёт больше времени.

Ноутбук сохранит все прогнозы в `submission_dity.csv` и упакует топ-10 каждой выдачи в `submission-top10-dity.txt`.
