# ИНСТРУКЦИЯ + ГОТОВЫЙ МЕГА-ПРОМТ ДЛЯ GOOGLE AI STUDIO (РЕАЛЬНАЯ ГРАФИКА, МУЗЫКА, ПОРТРЕТЫ И ДВИЖОК)

## 1. ТВОЙ ЖИВОЙ CDN-АССЕТНИК УЖЕ ОПУБЛИКОВАН НА GITHUB!
- **GitHub репозиторий:** `https://github.com/ntagirov43-eng/rpg-mega-assets`
- **Прямой CORS-CDN (работает прямо из AI Studio Build без ошибок):**
  `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main`
- **Полный JSON-манифест (515 реальных файлов, 24.96 МБ):**
  `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/assets_manifest.json`

### Что лежит в CDN прямо сейчас:
- **Тайлсеты RPG Maker MZ / LPC / Zelda 16x16:** 62 PNG-атласов (земля, дома, крыши, интерьеры, анимированная вода, скалы, пропсы)
- **Персонажи (4 направления, ходьба/атака/магия/двери):** 81 PNG-спрайтшитов
- **Монстры (волк LPC + 80 монстров Dungeon Crawl 32x32):** 86 PNG
- **Предметы, оружие, зелья, эффекты:** 120 PNG
- **Аниме-портреты с эмоциями и костюмами (Eileen VN + пиксель-портреты):** 15 PNG
- **UI и рамки RPG Maker / RPG GUI Kit + шрифт `ui_font.ttf`:** 17 PNG + 1 TTF
- **Музыка (BGM):** 7 полноценных треков (город, лес, интерьер, подземелье, пустоши, бой, мирная тема)
- **Звуковые эффекты (SFX):** 124 реальных `.ogg` звуков (удары, мечи, магия, добыча, шаги, сундуки, монстры)

---

## 2. ВАЖНОЕ ПРАВИЛО ПО GITHUB SYNC В AI STUDIO
1. **НЕ пушь** мои `.md` и `.zip` в репозиторий `geminimusor1`, где живёт код игры AI Studio — AI Studio при пуше удаляет все «чужие» файлы в репо.
2. Ассеты теперь живут в **отдельном** репозитории `ntagirov43-eng/rpg-mega-assets` и подгружаются игрой мгновенно по HTTPS через `cdn.jsdelivr.net` — AI Studio их никогда не сотрёт!

---

## 3. КОПИРУЙ И ВСТАВЛЯЙ ЭТОТ ПРОМТ В GOOGLE AI STUDIO BUILD ПРЯМО СЕЙЧАС

```markdown
# СРОЧНАЯ ПЕРЕДЕЛКА ГРАФИКИ, ДВИЖКА И ЗВУКА: ПОДКЛЮЧЕНИЕ РЕАЛЬНОГО CDN-ПАКА АССЕТОВ (500+ ФАЙЛОВ)

Текущая версия игры провалила тест графики (2/10): весь мир нарисован примитивами Canvas (`fillRect`/`arc`) и всё свалено в `src/App.tsx`.

## ЖЁСТКИЙ ЗАПРЕТ
С этого момента **КАТЕГОРИЧЕСКИ ЗАПРЕЩЕНО** рисовать деревья, дома, землю, воду, персонажей, монстров, сундуки и UI примитивами `fillRect` / `arc`. Все текстуры, персонажи, монстры, портреты, UI, музыка и звуки ДОЛЖНЫ загружаться из моего готового CORS-открытого CDN-ассетника!

## МОЙ РАБОЧИЙ CDN-МАНИФЕСТ (ПРОВЕРЕНО HTTP 200)
- Base URL: `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main`
- Full JSON Manifest (500+ ассетов с размерами и категориями): `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/assets_manifest.json`

### Главные проверенные URL для немедленного подключения:
**Тайлсеты (RPG Maker MZ LPC + Атласы):**
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_atlas/base_out_atlas.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_atlas/terrain_atlas.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/Exterior_Tiles.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/Interior.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/Interior_2.png` (1024x832)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/LPC_cliffs_grass.png` (384x288)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/Outside_Objects.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/Terrain_and_Outside.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_mz/wateranimate2.png` (576x386)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_props/Bluecarrot16_colonial.png` (1024x1024)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_props/Bluecarrot16_conifers.png` (1024x512)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_props/Bluecarrot16_cottage.png` (512x512)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_props/Bluecarrot16_doors.png` (512x512)
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/tilesets/lpc_props/Bluecarrot16_thatched-roof.png` (512x512)

**Персонажи 4-направленные (LPC 64x64: строки 0=вверх, 1=влево, 2=вниз, 3=вправо):**
- Герой (Greg): `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/characters/lpc_greg/walk.png`, `idle.png`, `slash.png`, `run.png`, `hurt.png`
- Спутница/NPC 1 (Sara): `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/characters/lpc_sara/walk.png`, `idle.png`, `spellcast.png`
- Спутница/NPC 2 (Shelby): `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/characters/lpc_shelby/walk.png`, `idle.png`, `shoot.png`
- Враг Волк: `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/monsters/lpc_wolf/` (и 80 монстров 32x32 в `monsters/dc32/` из `assets_manifest.json`)
- Предметы/оружие/зелья/эффекты: `items/dc32_*` и `items/dawnlike/` из `assets_manifest.json`

**Крупные аниме-портреты для диалогов (уровень MGQP / визуальных новелл):**
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/pixel_portraits/hero_greg_portrait.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/pixel_portraits/hero_sara_portrait.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/pixel_portraits/hero_shelby_portrait.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_annoyed.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_cheerful.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_excited.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_laughing.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_neutral.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_proud.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_sad.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_serious.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/portraits/vn_anime/eileen_surprised.png`

**UI / Рамки / Иконки:**
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/lpc_system/Window.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/lpc_system/IconSet.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/rpg_gui/RPG_GUI_v1.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/rpg_gui/paper_background.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/rpg_gui/wood_background.png`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/ui/lpc_system/Shadow1.png`

**Реальная музыка (BGM, зацикленная с кроссфейдом по локациям):**
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/battleThemeA.ogg`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/depths.ogg`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/forest.ogg`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/interior.ogg`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/peaceful-theme.ogg`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/town.mp3`
- `https://cdn.jsdelivr.net/gh/ntagirov43-eng/rpg-mega-assets@main/audio/bgm/wastes.ogg`

**Звуковые эффекты (SFX — 124 реальных .ogg файла):**
Загружай из `assets_manifest.json` -> `categories.audio_sfx` (папки `melee`, `hits`, `elements`, `gathering`, `loot`, `movement`, `creatures`, `dungeon`, `basic`).

---

## ЧТО НУЖНО СДЕЛАТЬ ПРЯМО СЕЙЧАС (ПОШАГОВО)
1. **Разбей монолит `src/App.tsx`** на чистые модули:
   - `src/assets/AssetManager.ts` (`crossOrigin = "anonymous"`, загрузка `assets_manifest.json` + всех базовых PNG с экраном загрузки и счётчиком).
   - `src/engine/GameLoop.ts` (Fixed Timestep 60 Гц вне React `useState` — никаких лагов!).
   - `src/render/TilemapRenderer.ts` (6 слоёв: земля/вода с плавными краями -> декор/цветы/камни/тени -> Y-sorted здания/деревья/персонажи/монстры -> верхние кроны/крыши поверх героя -> динамический свет день/ночь и тёплые окна/фонари -> RPG HUD).
   - `src/render/SpriteAnimator.ts` (нарезка 64x64 кадров LPC, плавная ходьба/удар в 4 направлениях + `imageSmoothingEnabled = false`).
   - `src/audio/SoundManager.ts` (автосмена BGM при переходе город/лес/интерьер/подземелье/бой + пул реальных SFX + разблокировка по первому клику).
   - `src/ui/DialogueBox.tsx` (полноценное диалоговое окно снизу с крупным аниме-портретом `portraits/vn_anime/eileen_*.png`, сменой эмоции по ходу диалога, именем и ветками выбора).
2. **Визуальный стандарт:** никаких кружков-деревьев, никаких жёлтых квадратов вместо окон и никаких человечков из прямоугольников! Каждое дерево, дом, дорога, берег, мост, фонтан, NPC и монстр ДОЛЖНЫ рисоваться `ctx.drawImage()` из загруженных PNG-атласов.
3. **Индикатор проверки (клавиша F3):** выводи реальный статус `CDN PNG Loaded: X/Y | Failed: Z | BGM: active | FPS`. Если хоть один URL упал — пиши в консоль конкретный URL.
4. **Самопроверка:** после генерации кода проверь, что все пути соответствуют `assets_manifest.json`, проект компилируется без ошибок TypeScript, и напиши отчёт с перечнем подключённых PNG и аудиофайлов.
```

---

## 4. ЧТО ДЕЛАТЬ ДАЛЬШЕ (ПОСЛЕ ТОГО КАК ГРАФИКА ЗАРАБОТАЕТ)
1. Проверь в превью AI Studio, что загрузились реальные тайлсеты, 4-направленный герой, аниме-портреты в диалогах и играет музыка после первого клика.
2. Нажми **Push changes to GitHub** в `geminimusor1` (чтобы зафиксировать красивую базу).
3. Затем прогоняй по очереди **Фазы 2–6** из файла `12_MY_MASTER_PROMPT_HARDCORE_RPG_6_PHASES_v2_RU.md` (огромный чанковый мир -> тяжёлый ИИ и граф слухов/предысторий -> хардкор + тысячи комбинаций крафта -> Red-Team самовзлом экономики -> 3 круга полного багфикса).
4. Если захочешь перенести игру на **Godot 4.7.2** под нативный Android `.apk` — все 9 500+ спрайтов, тайлсетов, портретов и 300+ звуков уже лежат в твоих ZIP-архивах в Telegram и на ПК `winsetup`.
