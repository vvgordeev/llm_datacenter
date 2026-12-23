# Пайплайн сбора сводки

Ежедневный сбор — скилл `/digest` (`.claude/skills/digest/SKILL.md`): источники из `config/sources.yaml`, дедуп через `data/state.json`, обогащение, ранжирование по рубрике impact_score, конспекты, билд, коммит. Там же — JSON-схема дневного файла и рубрика оценки.

## Скрипты (scripts/)

| Скрипт | Что делает |
|---|---|
| `build_site.py` | Пересобирает `data/index.json` из `data/daily/*.json` и копирует всё в `docs/data/`. Падает, если `date` внутри файла не совпадает с именем файла. |
| `gemini_video.py` | Конспект YouTube-видео через Gemini API (URL передаётся напрямую, видео не скачивается). Выход: JSON с двуязычными тезисами и таймкодами, у моментов-демонстраций `demonstration: true`. Требует `GEMINI_API_KEY`. Stdlib-only. |
| `extract_frames.py` | Кадры jpg по таймкодам: yt-dlp даёт прямой URL потока (≤720p), ffmpeg вырезает по кадру. `--from-summary` берёт моменты-демонстрации из вывода gemini_video.py. Инструменты ищутся в PATH, при отсутствии — pip-пакеты `yt-dlp` и `imageio-ffmpeg` (несёт бинарник ffmpeg); совсем без них — код возврата 3 (fallback: конспект без кадров). |
| `common.py` | Чистые функции: parse/format таймкодов, slugify, youtube_id. Покрыт unit-тестами. |

## Запуск по расписанию

Облачная routine Claude Code, cron `0 5 * * *` UTC (= 8:00 GMT+3): клонирует репо → `/digest` → push. Настройка — через `/schedule`; секрет `GEMINI_API_KEY` задаётся в окружении routine. Ручной пересбор — `/digest` локально.

Ограничение облачной песочницы (по данным `data/run_log/2026-07-09.json`): egress-прокси блокирует **большинство прямых fetch** — блоги вендоров (Anthropic, OpenAI, DeepMind, Meta, xAI, Mistral, DeepSeek), агрегаторы (smol.ai, tldr.tech), hn.algolia.com (все — 403). Стабильно доступны: WebSearch (основной канал discovery в облаке) и Gemini API (`generativelanguage.googleapis.com`) — видео анализируется по URL, сам Gemini скачивает его на своей стороне, в обход egress-прокси. Доступность youtube.com/googlevideo.com **нестабильна между прогонами**: 2026-07-09 домен был в trusted domains и кадры извлекались в облаке; 2026-07-18 весь youtube.com (RSS-лента, WebFetch, yt-dlp) давал CONNECT 403 на уровне прокси — RSS-discovery и extract_frames.py не работали, видео-конспекты собирались только по Gemini-тезисам без кадров. Перед RSS/yt-dlp — одна проверочная попытка; при 403 сразу WebSearch, без ретраев. Полные прямые fetch остальных источников — только в локальных прогонах.

Инцидент 2026-12-23: сеть была ограничена заметно сильнее обычного — заблокирован почти весь прямой WebFetch, включая домены, которые раньше обычно работали или имели обходной путь (simonwillison.net и сам обходной путь через `datasette.simonwillison.net/simonwillisonblog.db` — репозиторий `simonwillisonblog-backup` с 2026-08-06 перестал хранить ndjson-дамп в себе и теперь только собирает его на Fly/Datasette, т.е. обходной путь из SKILL.md п.4 для этой схемы уже не работает и сам новый URL тоже оказался заблокирован), latent.space, fastcompany.com, techcrunch.com, huggingface.co, arxiv.org, youtube.com (RSS и WebFetch). Доступны были только anthropic.com, claude.com, github.com/raw.githubusercontent.com и сам инструмент WebSearch/Gemini API. Из-за этого `expert_content` за 2026-12-23 собрать не удалось: WebSearch даёт только пересказы третьих лиц, которых недостаточно для добросовестного нарративного конспекта по первоисточнику (SKILL.md п.4). См. `data/run_log/2026-12-23.json`.

## Состояние и данные

- `data/daily/<date>.json` — дневная сводка, append-only после публикации (инвариант 1).
- `data/state.json` — дедуп: **только опубликованные** URL (source_url новостей + конспекты) и сюжеты (rolling 60 дней). Ссылки мнений/кейсов и отклонённые кандидаты сюда не пишутся — иначе фильтр нарастающе душит сбор (наблюдалось: 24 → 7 → 2 кандидата за три дня). При пересборе за день дублями считаются только URL, виденные ДО целевой даты. Продолжение сюжета с новым содержанием — включается с тем же cluster_id, скипаются только перепечатки.
- `data/run_log/<date>.json` — отчёт о сборе: статус каждого источника (ok/blocked/empty/error), счётчики кандидатов/опубликованного/отсева, статус видео-пайплайна. По нему видно, что реально доступно из облачной песочницы. Не копируется на сайт.
- Секция `aggregators` в sources.yaml — дайджест-источники для discovery (smol.ai, TLDR AI, linkblog Willison, HN API); в сводке всегда ссылки на первоисточники.
- **Discovery видео — RSS-first**: у видео-экспертов в sources.yaml есть `channel_id`; лента `youtube.com/feeds/videos.xml?channel_id=<ID>` отдаёт свежие ролики с датами мгновенно, тогда как индекс WebSearch отстаёт на 1–2 дня (инцидент 2026-07-13: пропущены ролики 11–12 июля, экспертная секция вышла пустой). Окно свежести экспертной секции — 7 дней непубликовавшегося.
- `docs/data/` — билд-артефакт, руками не править: перезаписывается build_site.py.
