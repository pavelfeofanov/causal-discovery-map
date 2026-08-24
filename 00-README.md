# Аудит causal discovery: каталог алгоритмов, реализаций и дельты

Комплект из трёх промптов для Claude Code. Цель — посчитать, **что опубликовано** в области causal discovery, **что из этого реализовано** и где, и получить **дельту**: алгоритмы, у которых есть статья, но нет реализации нигде.

## Порядок запуска

```
01-papers.md          → data/algorithms.json + papers/*.pdf
02-implementations.md → data/implementations.json
03-report.md          → report/causal-discovery-map.html
```

Этапы 1 и 2 независимы по источникам, но этап 2 нуждается в списке алгоритмов из этапа 1. Этап 3 склеивает оба.

## Требования к среде

- Claude Code с сетевым доступом
- `GITHUB_TOKEN` в окружении (без него GitHub API отдаёт 403 после ~60 запросов в час)
- `gh` CLI, `python3`, `requests`
- Каталог проекта пустой на старте

## Контракт данных

Оба файла — JSON-массивы. Этап 3 склеивает их по `id` ↔ `algorithm_id`. **Менять поля нельзя**, иначе третий этап не соберётся.

### data/algorithms.json

```json
{
  "id": "pc",
  "name": "PC",
  "full_name": "Peter–Clark algorithm",
  "family": "constraint-based",
  "data_regime": "iid",
  "output": "CPDAG",
  "handles_latent": false,
  "key_assumptions": ["causal sufficiency", "faithfulness", "acyclicity"],
  "year": 1991,
  "paper": {
    "title": "An Algorithm for Fast Recovery of Sparse Causal Graphs",
    "authors": "Spirtes, Glymour",
    "venue": "Social Science Computer Review 9(1)",
    "year": 1991,
    "arxiv": null,
    "doi": "10.1177/089443939100900106",
    "url": "https://doi.org/10.1177/089443939100900106",
    "url_verified": true
  },
  "pdf": "papers/pc_1991.pdf",
  "successors": ["fci", "pc-stable"],
  "sources": ["https://..."],
  "notes": ""
}
```

Допустимые `family`: `constraint-based`, `score-based`, `functional-causal-model`, `continuous-optimization`, `permutation-based`, `time-series`, `latent-variable`, `interventional`, `foundation-model`, `hybrid`, `other`.

Допустимые `data_regime`: `iid`, `time-series`, `interventional`, `heterogeneous`, `mixed`.

### data/implementations.json

```json
{
  "algorithm_id": "pc",
  "library": "causal-learn",
  "kind": "library",
  "entrypoint": "causallearn.search.ConstraintBased.PC.pc",
  "url": "https://github.com/py-why/causal-learn/blob/main/causallearn/search/ConstraintBased/PC.py",
  "docs_url": "https://causal-learn.readthedocs.io/en/latest/search_methods_index/Constraint-based%20causal%20discovery%20methods/PC.html",
  "language": "python",
  "level": 3,
  "evidence": ["https://..."],
  "last_release": "2026-05-18",
  "notes": ""
}
```

`kind`: `library` (пакет в реестре — PyPI, CRAN, Maven) | `paper-repo` (код при статье) | `fork` | `none`.

`level`: **3** — алгоритм заявлен как основной сценарий, есть документация и примеры; **2** — есть, но частный случай, без документации или как побочная возможность; **1** — экспериментально, заглушка, или требует внешней среды; **0** — отсутствует.

## Правила достоверности

Эти правила выведены из ошибок, допущенных при подготовке предыдущего отчёта. Их нарушение — основная причина брака.

1. **Релиз и коммит — разные вещи.** Активность коммитов не означает, что код доехал до пользователей. Фиксировать и дату последнего релиза, и дату последнего содержательного коммита отдельно.
2. **Коммиты ботов не считаются активностью.** `dependabot`, `renovate`, `pre-commit.ci` отфильтровывать перед оценкой.
3. **Кэш врёт.** Данные, полученные через веб-поиск, перепроверять через API или прямой запрос. Расхождение — повод предпочесть API.
4. **URL не конструировать.** В `url` попадает только адрес, который был открыт и вернул 200. Иначе `null` и `url_verified: false`.
5. **Отсутствие свидетельства ≠ свидетельство отсутствия.** Если реализация не найдена, писать `kind: "none"` и в `notes` указать, где искали. Утверждение «нет нигде» слабее утверждения «есть вот здесь».
6. **Каждая запись несёт `evidence`** — список URL, по которым сделан вывод.

## Что должно получиться на выходе

- `data/algorithms.json` — ожидаемо 80–150 записей
- `data/implementations.json` — ожидаемо 300–600 записей (алгоритм × библиотека)
- `papers/` — PDF, названные `{id}_{year}.pdf`
- `data/delta.json` — алгоритмы, где по всем библиотекам `level: 0` и нет `kind: "library"`
- `report/causal-discovery-map.html` — визуальный отчёт
