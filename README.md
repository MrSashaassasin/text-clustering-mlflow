# Text Clustering with Sentence Transformers, UMAP & MLflow

> Кластеризация текстов из датасета **20 Newsgroups** с отслеживанием экспериментов в **MLflow / DagsHub**.

---

## О проекте

Ноутбук реализует пайплайн очистки текстов, получения векторных представлений, снижения размерности через UMAP и логирования экспериментов в MLflow.

---

## Ключевые особенности

* Загрузка и очистка выбранных категорий датасета 20 Newsgroups.
* Эмбеддинги текстов через Sentence Transformers и проекция UMAP.
* Логирование метрик и параметров в MLflow (токен `DAGSHUB_TOKEN` удалён перед публикацией — задаётся через переменную окружения).

---

## Технологический стек

| Компонент | Технология |
| :--- | :--- |
| Язык | Python 3.x |
| NLP | `sentence-transformers`, `fetch_20newsgroups` |
| Снижение размерности | UMAP (`umap-learn`) |
| Трекинг экспериментов | MLflow / DagsHub |

---

## Структура проекта

```text
text-clustering-mlflow/
├── text_clustering_mlflow.ipynb
└── README.md
```

---

## Автор

| Имя | GitHub | Почта |
| :--- | :--- | :--- |
| **Малахов Александр Александрович** | [@MrSashaassasin](https://github.com/MrSashaassasin) | mrsashaassasin9@gmail.com |
