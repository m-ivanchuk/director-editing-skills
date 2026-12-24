# Director Editing Skills (`director-editing-skills`)

Библиотека глобальных скиллов для **Antigravity**: базовый слой классического киномонтажа и серия режиссёрских пресетов (`edit-*`) для анализа и недеструктивного перемонтажа видео прямо в чате Antigravity.

## Структура репозитория

```text
director-editing-skills/
├── .gitignore
├── AGENTS.md
├── README.md
└── skills/
    ├── cinematic-editing/
    │   ├── SKILL.md
    │   └── references/
    │       ├── director_preset_template.md
    │       └── operator_pipeline.md
    └── edit-george-miller/
        ├── SKILL.md
        └── references/
            └── miller_craft_cheatsheet.md
```

## Доступные скиллы

| Скилл | Назначение |
| :--- | :--- |
| `cinematic-editing` | Базовый слой: правило 180°, *match on action*, *jump cuts*, крупности, темпоритм/ASL, J/L-cut, цвет/композиция и EDL-план перемонтажа. |
| `edit-george-miller` | Режиссёрский пресет по Джорджу Миллеру (*Mad Max: Fury Road*): *crosshair framing*, *eye-trace* по сетке 3×3, жёсткие векторы X/Z, *undercranking / varispeed*, перкуссионная сшивка, тест без звука и два нулевых табу. |

> Тегать два скилла не нужно: достаточно тегнуть `edit-george-miller` — он автоматически подгружает базовый слой `cinematic-editing` из соседней папки `skills/cinematic-editing/SKILL.md`.

## Вектор использования в агентном пайплайне

Подробная инструкция для агентов зафиксирована в [AGENTS.md](./AGENTS.md) и [operator_pipeline.md](./skills/cinematic-editing/references/operator_pipeline.md):

1. **Pre-Production:** проверка идеи/сценария → монтажный план и режиссура с **названиями шотов** и **таймкодами**.
2. **QC-рендер:** обязательный запрос рендера с вшитым таймкодом и названием шота для точной привязки.
3. **Post-Render Audit:** поиск ошибок монтажа, проверка консистентности (персонажи / география / повествование), аудит визуального шума → выдача **`.md`-файла с правками для агента-оператора**.

---

## Разовая настройка на новом / офисном компьютере

### 1. Склонировать репозиторий

**macOS / Linux:**
```bash
git clone https://github.com/m-ivanchuk/director-editing-skills.git ~/Documents/GitHub/director-editing-skills
```

**Windows (PowerShell):**
```powershell
git clone https://github.com/m-ivanchuk/director-editing-skills.git "$env:USERPROFILE\Documents\GitHub\director-editing-skills"
```

### 2. Зарегистрировать папку `skills/` глобально в Antigravity

Открой (или создай) файл глобальной конфигурации:
- **macOS / Linux:** `~/.gemini/config/skills.json`
- **Windows:** `%USERPROFILE%\.gemini\config\skills.json`

Добавь путь к `skills/` внутри репозитория:

**macOS / Linux:**
```json
{
  "entries": [
    {
      "path": "~/Documents/GitHub/director-editing-skills/skills"
    }
  ]
}
```

**Windows (замени `<USERNAME>` на своё имя пользователя):**
```json
{
  "entries": [
    {
      "path": "C:/Users/<USERNAME>/Documents/GitHub/director-editing-skills/skills"
    }
  ]
}
```

*(Если в `skills.json` уже есть другие записи, просто добавь новый объект `{ "path": "..." }` в массив `"entries"`.)*

После этого скиллы автоматически доступны во всех проектах и чатах Antigravity.

---

## Ежедневная синхронизация (дом ↔ офис)

- **После правок или добавления нового режиссёра:**
  ```bash
  cd ~/Documents/GitHub/director-editing-skills
  git add .
  git commit -m "feat: add edit-<director> preset"
  git push
  ```
- **На втором компьютере:**
  ```bash
  cd ~/Documents/GitHub/director-editing-skills
  git pull
  ```

---

## Как добавлять новые режиссёрские пресеты

Используй шаблон [director_preset_template.md](./skills/cinematic-editing/references/director_preset_template.md):

1. Создай папку `skills/edit-<director-slug>/`.
2. Добавь `SKILL.md` (с YAML frontmatter `name: edit-<director-slug>` и ссылкой на базовый слой `../cinematic-editing/SKILL.md`).
3. При необходимости вынеси справочные материалы, канонический JSON из NotebookLM и рецепты `ffmpeg` в `skills/edit-<director-slug>/references/`.
4. Закоммить и запушь — после `git pull` новый пресет сразу появится на всех компьютерах.
