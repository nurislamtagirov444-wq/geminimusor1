# [GITHUB UPGRADED v2] .cursorrules + AI-скрипты (ai_coder, ai_code_review, ai_translator)

**Исходники GitHub (`nurislamtagirov444-wq/nurislamtagirov444-wq.github.io`):**
- `.cursorrules`
- `README.md`
- `ai_coder.py`
- `scripts/ai_code_review.py`
- `scripts/ai_translator.py`

**Что найдено и улучшено в v2:**
- В исходных `ai_coder.py`, `ai_code_review.py` и `ai_translator.py` использовалась нестабильная библиотека `g4f` (`g4f.ChatCompletion.create(model="gpt-4")`), которая постоянно ломается и не поддерживает нормальный контроль моделей/таймаутов.
- Заменено на чистый, надёжный универсальный клиент под любой **OpenAI-compatible облачный API** (OpenRouter / Groq / Gemini OpenAI-compat / GitHub Models) с ключом из `.env`, строгой типизацией и валидацией XML в переводчике.
- `.cursorrules` расширен жёсткими правилами качества, безопасности, запретом локальных LLM и обязательной самопроверкой.

---

## 1. УЛУЧШЕННЫЙ `.cursorrules` (КОПИРОВАТЬ В КОРЕНЬ ПРОЕКТА)

```markdown
# Правила для AI-ассистентов (Cursor, GitHub Copilot, Claude, AI Studio)

## Стек и контекст
- Проект содержит Android-приложения (Kotlin, Jetpack Compose / ViewBinding) и Python-инструменты автоматизации.
- Общение и комментарии к бизнес-логике — на русском языке, имена символов/классов/переменных — на английском.

## Обязательные стандарты кода
1. **Python:** Python 3.11+, строгие Type Hints, PEP-8 (`black`/`ruff`), никаких `g4f` и ненадёжных скрейперов — только официальные/OpenAI-compatible клиенты (`httpx` / `openai`) с таймаутами и обработкой исключений.
2. **Android / Kotlin:** Kotlin Coroutines + Flow, разделение UI и бизнес-логики (MVVM), запрет блокировки Main Thread, корректная обработка кнопки `Back` и жизненного цикла Activity/Compose.
3. **Безопасность:** Никаких захардкоженных ключей, токенов, паролей и URL с кредами. Все секреты только в `.env` / `local.properties` (оба в `.gitignore`).
4. **Запрет локальных LLM:** Не добавлять Ollama и локальные веса.
5. **Чистый diff:** Не удалять существующий рабочий код, не оставлять `// TODO` и заглушки.
6. **Проверка перед сдачей:** Прогонять `make format`, `make lint`, `python -m py_compile` или `./gradlew assembleDebug` (если доступно).
```

---

## 2. УЛУЧШЕННЫЙ УНИВЕРСАЛЬНЫЙ КЛИЕНТ + РЕВЬЮ + ПЕРЕВОДЧИК (ВМЕСТО СЛОМАННОГО `g4f`)

Сохрани как `scripts/ai_client.py` (переменные задаются в `.env`: `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL`):

```python
import os
import subprocess
import sys
import xml.etree.ElementTree as ET
from pathlib import Path
import httpx

BASE_URL = os.getenv("AI_BASE_URL", "https://openrouter.ai/api/v1").rstrip("/")
API_KEY = os.getenv("AI_API_KEY", "").strip()
MODEL = os.getenv("AI_MODEL", "google/gemini-2.5-flash")


def call_llm(system_prompt: str, user_prompt: str, temperature: float = 0.2) -> str:
    if not API_KEY:
        raise RuntimeError("Не задан AI_API_KEY в переменных окружения (.env).")
    payload = {
        "model": MODEL,
        "temperature": temperature,
        "messages": [
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": user_prompt},
        ],
    }
    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}
    with httpx.Client(timeout=60.0) as client:
        r = client.post(f"{BASE_URL}/chat/completions", json=payload, headers=headers)
        r.raise_for_status()
        return r.json()["choices"][0]["message"]["content"]


def run_code_review() -> None:
    diff = subprocess.run(["git", "diff", "--staged"], capture_output=True, text=True).stdout
    if not diff.strip():
        diff = subprocess.run(["git", "diff"], capture_output=True, text=True).stdout
    if not diff.strip():
        print("Нет изменений для ревью.")
        return
    sys_p = (
        "Ты Senior Code Reviewer. Проверь git diff на баги, утечки секретов, "
        "гонки состояний и проблемы производительности. Отвечай кратко, по делу, на русском."
    )
    print(call_llm(sys_p, f"Проверь diff (до 12000 символов):\n\n{diff[:12000]}", temperature=0.1))


def translate_android_xml(xml_path: str, target_lang: str) -> str:
    raw_xml = Path(xml_path).read_text(encoding="utf-8")
    ET.fromstring(raw_xml)  # Валидация исходного XML до отправки
    sys_p = (
        "Ты профессиональный локализатор Android-игр и новелл. "
        "Верни ТОЛЬКО валидный XML без Markdown-обёрток. Не меняй имена тегов, "
        "атрибуты name и плейсхолдеры (%s, %d)."
    )
    translated = call_llm(sys_p, f"Переведи на {target_lang}:\n\n{raw_xml}", temperature=0.2)
    translated = translated.strip().removeprefix("```xml").removeprefix("```").removesuffix("```").strip()
    ET.fromstring(translated)  # Валидация результата — защита от битой сборки Android!
    return translated


if __name__ == "__main__":
    mode = sys.argv[1] if len(sys.argv) > 1 else "help"
    if mode == "review":
        run_code_review()
    elif mode == "ask" and len(sys.argv) > 2:
        print(call_llm("Ты Senior разработчик. Пиши чистый, рабочий код без воды.", " ".join(sys.argv[2:])))
    elif mode == "translate" and len(sys.argv) >= 4:
        print(translate_android_xml(sys.argv[2], sys.argv[3]))
    else:
        print("Использование: python ai_client.py [review | ask <запрос> | translate <strings.xml> <язык>]")
```

---

## ПОДСКАЗКИ ПО ПРИМЕНЕНИЮ
1. В старом `ai_translator.py` перевод мог сломать XML-теги и завалить сборку Android. В новой версии добавлена жёсткая проверка `ET.fromstring()` до и после перевода.
2. В старом `ai_code_review.py` обрезался diff на 3000 символов и не проверялись staged-изменения (`git diff --staged`). Теперь проверяется сначала staged, лимит расширен до 12 000 символов.
3. Положи `.env` с `AI_BASE_URL`, `AI_API_KEY`, `AI_MODEL` локально и добавь `.env` в `.gitignore`.

---

## ГОТОВЫЕ ПРОМТЫ ДЛЯ ЭТОГО РЕПОЗИТОРИЯ

**Промт 1 — Доработка `AnimeNovelApp` / `AIAppManager` (Kotlin):**
> Проанализируй `MainActivity.kt` и `activity_main.xml` в `AnimeNovelApp`. Переведи архитектуру на чистый MVVM (ViewModel + StateFlow), добавь сохранение прогресса новеллы и корректную обработку кнопки Back без утечек памяти.

**Промт 2 — Автоматический аудит PR/коммита:**
> Проведи строгий code review этого diff по правилам `.cursorrules`: выпиши только реальные баги (CRITICAL/HIGH), риски утечки секретов и конкретные исправления в формате «Было / Стало».
