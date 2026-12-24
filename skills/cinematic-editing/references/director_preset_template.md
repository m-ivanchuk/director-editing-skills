# Шаблон режиссёрского пресета (`edit-<director-slug>`)

Используй этот шаблон для расширения серии режиссёрских спецификаторов в репозитории `director-editing-skills` (например: `edit-edgar-wright`, `edit-guy-ritchie`, `edit-wes-anderson`, `edit-david-fincher`, `edit-christopher-nolan`).

## 1. Размещение и нейминг

```text
skills/edit-<director-slug>/
├── SKILL.md                           # Основная инструкция + YAML frontmatter
└── references/
    └── <director>_craft_cheatsheet.md # Канонический JSON/источники, метрики, FFmpeg-рецепты
```

Правила нейминга:
- Папка и поле `name` в frontmatter совпадают, строчные буквы и дефис: `edit-<director-slug>`.
- Префикс `edit-` объединяет всю серию и позволяет мгновенно тегать любой пресет в чате Antigravity.

## 2. YAML Frontmatter

```yaml
---
name: edit-<director-slug>
description: >-
  <Director Name> (<Signature Film>) editing style analyzer and re-edit guide,
  built on top of cinematic-editing. Use when auditing or re-editing video for
  <key techniques in English and Russian>.
---
```

## 3. Обязательные разделы `SKILL.md`

1. **Базовый слой и переопределения (ОБЯЗАТЕЛЬНЫЙ ПЕРВЫЙ ШАГ)**
   - Явное указание прочитать соседний базовый файл `../cinematic-editing/SKILL.md` в папке `skills/` этого репозитория.
   - Таблица/список **Overrides**: какие классические правила базы этот режиссёр осознанно нарушает, заостряет или заменяет (например: правило третей → центровка, ровный ASL → гиперкинетика, ровные 24 fps → varispeed).

2. **ДНК режиссёра (Director DNA)**
   - `core_philosophy` — одна формулировка главного художественного закона.
   - Фирменный визуально-композиционный приём.
   - Фирменный темпоритм / ASL и манипуляции временем.
   - Симбиоз звука, музыки и склеек.
   - **Абсолютные табу (`taboos`)** — что мгновенно ломает стиль (маркируются `[P0 — TABOO]`).

3. **Специализированный протокол инспекции в Antigravity**
   - Рекомендуемые FPS и `MediaResolution` для Macro Pass и Micro Pass под конкретный стиль (например, высокий FPS для визуальной комедии Эдгара Райта или экшена Джорджа Миллера; более широкий обзор для длинных планов Кубрика/Иньярриту).
   - Дополнительные проверки (например, тест без звука, детекция битов, проверка геометрии симметрии).

4. **Диагностические столпы (4–6 разделов)**
   - Каждый столп содержит: **критерий оценки**, **типичную ошибку**, и **практический фикс на перемонтаже без пересъёмки**.

5. **Обязательный формат вывода**
   - Паспорт стиля / Scorecard (ключевые метрики и оценки `/10`).
   - Разбор по столпам с `[MM:SS]`, фактами и диагнозом.
   - Лог нарушений табу (если есть).
   - **Таблица ТЗ на перемонтаж (EDL / Action Plan)**: `Таймкод | Приоритет | Узел | Наблюдение | Конкретная правка`.
   - Ссылка на `./references/<director>_craft_cheatsheet.md` для FFmpeg-рецептов (если пользователь просит выполнить перемонтаж).

## 4. Идея будущей серии `edit-*`

- `edit-george-miller` — *Mad Max: Fury Road* (crosshair framing, eye-trace, directional lock, undercranking, percussive symphony) — **готов**.
- `edit-edgar-wright` — *Baby Driver / Cornetto* (audio-locked cuts, match cuts, whip pans, rhythmic comedy beats).
- `edit-guy-ritchie` — *Snatch / Sherlock Holmes* (speed ramping, kinetic jump-cuts, visual punchlines, rhythmic montage).
- `edit-wes-anderson` — *Grand Budapest Hotel* (planimetric symmetry, whip pans, deadpan timing, centered tableau).
- `edit-david-fincher` — *Social Network / Zodiac* (invisible surgical cuts, camera movement matching, precision tension pacing).
