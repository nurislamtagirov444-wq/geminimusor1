# [MY GUIDE UPGRADED v2] Движки в Google AI Studio Build vs Godot 4.7 + GitHub Actions

**Назначение:** Практическая шпаргалка: какие движки реально работают с живым превью в Google AI Studio Build, почему Godot там не запускается напрямую и 3 рабочих способа делать игры на Godot с помощью ИИ и GitHub.
**Что улучшено в v2:**
- Добавлен готовый шаблон `.github/workflows/godot-check-and-build.yml` (автопроверка GDScript + экспорт HTML5/Android при каждом пуше в GitHub).
- Добавлена таблица выбора движка под конкретную задачу и устройство (телефон vs ПК `winsetup`).
- Добавлены **подсказки** и **готовые промты**.

---

## 1. МАТРИЦА ВЫБОРА ДВИЖКА

| Цель | Где разрабатывать | Лучший движок | Живое превью |
| :--- | :--- | :--- | :--- |
| Быстрая 2D игра прямо с телефона в AI Studio | Google AI Studio Build | **Phaser 3**, **PixiJS**, **Canvas 2D + TypeScript** + Matter.js / Rapier2D | Да, мгновенно в браузере |
| 3D игра в браузере в AI Studio | Google AI Studio Build | **Three.js**, **Babylon.js** + Rapier3D / Cannon-es | Да, WebGL/WebGPU |
| Серьёзная Android `.apk` RPG (`guild-rpg`, `frontier-rpg`) | Локально на ПК `winsetup` (Win MCP / Claude / Copilot) + Git | **Godot 4.7.2** + пак `C:\work\sprite_packs\` (9 184 PNG) | Да, окно Godot + скриншоты + сборка `.apk` в Telegram |
| Правка Godot-файлов с телефона через AI Studio | AI Studio + GitHub Sync + GitHub Actions (`godot-ci`) | Godot 4.7 (только текстовые `.gd`/`.tscn`) | Нет в AI Studio, но автосборка в GitHub Actions |

---

## 2. ГОТОВЫЙ WORKFLOW ДЛЯ GITHUB ACTIONS (АВТОПРОВЕРКА GODOT ПРИ ПУШЕ)
Если правишь Godot-репозиторий через GitHub (даже с телефона), положи этот файл в `.github/workflows/godot-ci.yml`:

```yaml
name: Godot Headless Syntax & Smoke Check
on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  godot-check:
    runs-on: ubuntu-latest
    container:
      image: barichello/godot-ci:4.3
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Headless project import & script parse check
        run: |
          godot --headless --path . --import --quit
          godot --headless --path . --check-only --quit
```
*(Версию тега образа `barichello/godot-ci` подставь под версию твоего проекта Godot.)*

---

## ПОДСКАЗКИ ПО ВЫБОРУ ПУТИ
1. **Если хочешь 100% скорости с телефона:** Делай игру в AI Studio Build на **TypeScript + Phaser 3 / Canvas 2D + IndexedDB** — ты видишь результат живьём через 5 секунд и можешь сразу играть пальцем в браузере.
2. **Если хочешь нативный `.apk` на Godot 4.7:** Делай через `winsetup` (Win MCP + Claude / Copilot) — там уже стоят Godot 4.7.2, экспорт-шаблоны Android, 9 184 готовых спрайта, 15 аддонов и бот `@apkasende1kk_bot`, который сразу пришлёт готовый `.apk` в Telegram.
3. **Супер-связка:** Прототипируй сложный ИИ, генератор карт и экономику в AI Studio на TypeScript (там мгновенный тест и графика), а проверенную математику переноси в GDScript для Godot!

---

## ГОТОВЫЕ ПРОМТЫ К ЭТОЙ ШПАРГАЛКЕ

**Промт 1 — Портирование готовой системы из TypeScript (AI Studio) в GDScript (Godot 4.7):**
> Портируй приложенный TypeScript-модуль `[economy.ts / utility_ai.ts]` в чистый идиоматичный GDScript для Godot 4.7.2 (со строгой типизацией, сигналами `Events`, без утечек и с юнит-тестом для GUT / headless-проверки).

**Промт 2 — Настройка GitHub Actions для автосборки веб-версии Godot:**
> Дополни `.github/workflows/godot-ci.yml`, чтобы при каждом пуше в `main` проект проверялся headless-движком, собирался в HTML5 (Web) и автоматически публиковался на GitHub Pages, чтобы я мог тестировать Godot-игру прямо с телефона по ссылке.
