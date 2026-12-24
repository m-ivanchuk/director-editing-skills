# Настройка `director-editing-skills` на офисном компьютере

Короткая инструкция для разового развёртывания и синхронизации глобальных скиллов киномонтажа между домашним и офисным компьютерами.

Репозиторий (private): https://github.com/m-ivanchuk/director-editing-skills

---

## Шаг 1. Склонировать репозиторий

Так как репозиторий **приватный**, убедись, что на офисном компе есть доступ к GitHub-аккаунту `m-ivanchuk` (если используешь `gh` CLI — предварительно выполни `gh auth login -h github.com -p https -w`).

### macOS / Linux
```bash
git clone https://github.com/m-ivanchuk/director-editing-skills.git ~/Documents/GitHub/director-editing-skills
```
*(или через `gh`:)*
```bash
gh repo clone m-ivanchuk/director-editing-skills ~/Documents/GitHub/director-editing-skills
```

### Windows (PowerShell)
```powershell
git clone https://github.com/m-ivanchuk/director-editing-skills.git "$env:USERPROFILE\Documents\GitHub\director-editing-skills"
```
*(или через `gh`:)*
```powershell
gh repo clone m-ivanchuk/director-editing-skills "$env:USERPROFILE\Documents\GitHub\director-editing-skills"
```

---

## Шаг 2. Прописать глобальный `skills.json` в Antigravity

Открой (или создай, если его ещё нет) файл конфигурации:
- **macOS / Linux:** `~/.gemini/config/skills.json`
- **Windows:** `%USERPROFILE%\.gemini\config\skills.json`

### macOS / Linux
```json
{
  "entries": [
    {
      "path": "~/Documents/GitHub/director-editing-skills/skills"
    }
  ]
}
```

### Windows (замени `<USERNAME>` на имя своей учётной записи)
```json
{
  "entries": [
    {
      "path": "C:/Users/<USERNAME>/Documents/GitHub/director-editing-skills/skills"
    }
  ]
}
```

> **Если `skills.json` уже существует** и в нём есть другие папки — не перезаписывай файл, просто добавь новый объект `{ "path": "..." }` в массив `"entries"`.

---

## Шаг 3. Проверка в Antigravity

Открой любой чат (новый или существующий) и проверь, что оба скилла доступны:
- **`cinematic-editing`** — базовый слой классического киномонтажа.
- **`edit-george-miller`** — режиссёрский пресет по Джорджу Миллеру (*Mad Max: Fury Road*).

> **Важно:** тегать два скилла не нужно. Если нужен стиль Миллера, тегни только `edit-george-miller` — он сам подтянет базу `cinematic-editing` из соседней папки `skills/`.

*(Если в офисе когда-то раньше копировались локальные дубли в `~/.gemini/config/skills/cinematic-editing` или `edit-george-miller` — удали их, чтобы единственным источником правды был этот репозиторий.)*

---

## Шаг 4. Ежедневная синхронизация (дом ↔ офис)

**Забрать свежие скиллы / правки:**
```bash
cd ~/Documents/GitHub/director-editing-skills && git pull
```

**Отправить свои изменения на GitHub:**
```bash
cd ~/Documents/GitHub/director-editing-skills && git add . && git commit -m "feat: update director presets" && git push
```
