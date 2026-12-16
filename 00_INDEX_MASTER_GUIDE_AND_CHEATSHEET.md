# MASTER INDEX — Полный пакет твоих улучшенных файлов v2 (GitHub + Наши промты)

В этом пакете собраны **все 13 доработанных и улучшенных файлов v2** (каждый с пояснением, что улучшено, практическими подсказками и готовыми промтами для запуска), а также два ZIP-архива:
- `ALL_IMPROVED_FILES_v2_WITH_PROMPTS.zip` — все 14 улучшенных файлов одним архивом.
- `ALL_GITHUB_RAW_ORIGINALS.zip` — все 38 сырых оригинальных файлов со всех твоих GitHub-репозиториев.

---

## КАРТА ВСЕХ ФАЙЛОВ: ЧТО И КУДА ВСТАВЛЯТЬ

### ЧАСТЬ 1 — УЛУЧШЕННЫЕ ФАЙЛЫ С ТВОЕГО GITHUB (v2)
1. **`01_GH_OdeKitAi_PROMPT_STRATEGIST_v2_RU.md`**
   *Откуда:* `-Ode-KitAi/PROMPT.md` + `prompts/arena-agent-mode-strategist-ru.md`.
   *Куда:* Arena AI / AI Studio / Claude — когда нужен трезвый 4-стадийный стратег-архитектор без воды и без локальных LLM.
2. **`02_GH_OdeKitAi_AGENTS_CLOUD_ONLY_v2_RU.md`**
   *Откуда:* `-Ode-KitAi/AGENTS.md`.
   *Куда:* Класть в корень любого GitHub-репозитория под именем `AGENTS.md` (вычищен Ollama, добавлена защита секретов и Git-дисциплина).
3. **`03_GH_OdeKitAi_SYSTEM_RU_v2.txt`**
   *Откуда:* `-Ode-KitAi/web/prompts/system-ru.txt`.
   *Куда:* Системный промт для собственного веб-чата / Telegram-бота / лёгкого облачного ассистента.
4. **`04_GH_OdeKitAi_DOCS_CLOUD_ANDROID_GITHUB_v2_RU.md`**
   *Откуда:* 6 файлов документации `-Ode-KitAi/docs/*` + `README.md`.
   *Куда:* Твоя единая справка по связке Android + ПК + GitHub + бесплатные облачные провайдеры с фоллбэком.
5. **`05_GH_GithubIO_CURSORRULES_AND_SCRIPTS_v2.md`**
   *Откуда:* `nurislamtagirov444-wq.github.io` (`.cursorrules`, `ai_coder.py`, `ai_code_review.py`, `ai_translator.py`).
   *Куда:* Новые `.cursorrules` + готовый `scripts/ai_client.py` (сломанный `g4f` заменён на стабильный `httpx` + XML-валидация Android-переводов).
6. **`06_GH_Chatbot_ULTRACITE_GUIDE_AND_PROMPTS_v2_RU.md`**
   *Откуда:* `chatbot/.cursor/rules/ultracite.mdc`.
   *Куда:* Выжимка строгих правил TypeScript/React + главный лайфхак спасения FPS в играх AI Studio Build (вынос игрового цикла из `useState`).
7. **`07_GH_GuildRPG_RULES_BIBLE_CLAUDE_PACK_v2_RU.md`**
   *Откуда:* `ntagirov43-eng/guild-rpg` (`RULES.md`, `CLAUDE_TEMPLATE.md`, `GAME_BIBLE.md`, `ROADMAP.md`).
   *Куда:* Единый рабочий пакет для разработки **Guild RPG (Godot 4.7.2)** + 4 готовых боевых промта по открытым задачам твоего `ROADMAP.md`.
8. **`08_GH_Geminimusor1_Hahahah_SYNC_FIX_GUIDE.md`**
   *Откуда:* диагностика `geminimusor1` и `hahahah`.
   *Куда:* Инструкция, как развисить зависший `Loading file differences` в Google AI Studio и допушить код игры на GitHub.

### ЧАСТЬ 2 — УЛУЧШЕННЫЕ НАШИ ПРОМТЫ И ГАЙДЫ ИЗ ЭТОГО ЧАТА (v2)
9. **`09_MY_SYSTEM_PROMPT_GAME_ARCHITECT_v2_RU.md`**
   *Куда:* `System Instructions` в Google AI Studio (русская версия архитектора игр, анти-нейрослоп, React FPS-защита, IndexedDB, хирургический дебаг).
10. **`10_MY_SYSTEM_PROMPT_ABSOLUTE_ARCHITECT_v2_EN.md`**
    *Куда:* `System Instructions` в Google AI Studio / Claude (сверхжёсткая английская версия формата ABSOLUTE 131 IQ + Anti-Gaslighting — максимальная дисциплина модели).
11. **`11_MY_PROMPT_OPEN_WORLD_RPG_MAKER_5_TESTS_v2_RU.md`**
    *Куда:* В чат агента для создания огромной Top-Down RPG уровня топ-игр RPG Maker с автотестами и 5 живыми прогонами.
12. **`12_MY_MASTER_PROMPT_HARDCORE_RPG_6_PHASES_v2_RU.md`**
    *Куда:* В чат агента для создания огромной хардкорной RPG по 6 фазам (тяжёлый ИИ + граф предысторий/слухов + тысячи комбинаций крафта + Red-Team самовзлом экономики + 3 круга полировки).
13. **`13_MY_GUIDE_ENGINES_GODOT_AISTUDIO_GITHUB_v2_RU.md`**
    *Куда:* Шпаргалка по движкам в AI Studio vs Godot 4.7 + готовый `.github/workflows/godot-ci.yml`.

---

## БЫСТРАЯ ШПАРГАЛКА: КАКАЯ СВЯЗКА ЛУЧШЕ ВСЕГО ПРЯМО СЕЙЧАС
- **Делаешь хардкорную игру в Google AI Studio Build:**
  `System Instructions` = файл **`10`** (или **`09`**) + в чат отправляешь файл **`12`** (строго по 1 фазе за раз + Push в GitHub после каждой фазы!).
- **Допиливаешь `guild-rpg` на Godot 4.7:**
  Открываешь файл **`07`**, берёшь один из 4 готовых промтов по `ROADMAP.md` и запускаешь через Claude / Copilot / Win MCP.
- **Чинишь код или ревьюишь репозиторий:**
  Используешь файл **`01`** + **`05`** + **`06`**.
