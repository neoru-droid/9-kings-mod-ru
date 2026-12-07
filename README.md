<!-- NEORU_EN_START -->
[Русский ↓](#user-content-ru) · [English Showcase](https://neoru-droid.github.io/en/games/9-kings/)

# 9 Kings - King's Table Mod Menu v1.3 & Cheat Engine Table (.CT)

Native in-game mod menu ([`winhttp.dll`](https://github.com/neoru-droid/9-kings-mod-ru/releases/latest), native **EN / RU** header switch, Steam Deck / gamepad `L3 + R3`), Cheat Engine table (`.CT`), and starter save for **9 Kings** single-player (tested on Steam `v1.0.5` build `26957174` and GOG `60257171034018028`). Auto-disables in PvP / multiplayer.

**[Video demo, screenshots & download on the Showcase](https://neoru-droid.github.io/en/games/9-kings/)**

Mirror: [GitHub Releases](https://github.com/neoru-droid/9-kings-mod-ru/releases/latest) · Optional support & patch alerts: [Boosty](https://boosty.to/cd_tixo/posts/e2c3875c-7774-4746-8ce8-1cc6cbf8458a)

Interface: EN / RU

## Features (v1.3)

- **Free Rerolls (cost 0 on every screen):** card shop, royal decrees, merchant cards, merchant store, diplomat, prophet, and king reroll all cost `0` gold while enabled, with clean rollback on toggle off, `Alt+0`, or PvP auto-guard.
- **5x5 Tile & Unit Architect:** unlock individual or all 25 tiles, live **Swap Tile** (`Tile A <-> Tile B`), direct card Place/Replace onto unlocked tiles, `+1/-1` Level, `+5/-5` Troops, mass `+1 Level`, and Clear Tile.
- **Hand Deck Builder:** live Hand Cards strip with 1-click `[x]` remove, Clear Hand, 140-card catalog with 11 king suit filters, and 3 user-saveable Hand Deck Presets persisted across runs.
- **Army Damage & HP Multipliers:** smooth `1x / 2x / 3x / 5x / 10x` Damage and HP toggles for your army with clean rollback via `Alt+0`.
- **145 Royal Decrees, Diplomacy & 10 Kings:** apply any decree in 1 click, toggle Enemy/Ally diplomacy, unlock all 10 kings (Lv. 99) and 81 trials without touching achievements.
- **12 Quick Seals & Safety:** `+100/+1K` gold, invincible Castle & Army, 1 HP foes, 0-cost rerolls, Merchant every year, `1x-6x` speed, Comfort/Empire presets, `80% / 100% / 125%` UI scale (Steam Deck ready), offline save backup, and `Alt+0` full reset.
- **Cheat Engine `.CT` v1.3 & Starter Save:** 4 reversible scripts (including 0-cost rerolls with byte restore) and `9KingsSettings.json` (all 10 kings Lv. 99, 0 achievements unlocked).

## Install

1. **Windows (Steam & GOG):** extract `payload\files\winhttp.dll` from `9Kings-ModMenu-RU-v1.3.zip` next to `9Kings.exe`. Press `F1` (`F2 / Insert / Home` or gamepad `L3 + R3`) in-game. Delete `winhttp.dll` to uninstall.
2. **Steam Deck / Linux (Proton):** run `sh install-steamdeck.sh --lang en` and add `WINEDLLOVERRIDES="winhttp=n,b" %command%` to Steam Launch Options.
3. **Cheat Engine `.CT` / Starter Save:** open `9Kings_RU_v1.3.CT` in Cheat Engine 7.5+ (`9Kings.exe`); copy `9KingsSettings.json` into `%USERPROFILE%\AppData\LocalLow\SadSocket\9Kings\`.

## VirusTotal

- [9Kings-ModMenu-RU-v1.3.zip (0/67)](https://www.virustotal.com/gui/file/47a1e82c71821aa3fabef16d6e4fa8aa5fc983105f73bb261f6173761922722b)
- [9Kings-CheatTable-RU-v1.3.zip (0/64)](https://www.virustotal.com/gui/file/8b1d139e38ee2fccab6c4079566272e4b40ae3a87b5fe8a66fee26c2233e7dbc)
- [9Kings_RU_v1.3.CT (0/61)](https://www.virustotal.com/gui/file/6ca33c7950de88cf82c4692ead81991bc59ff24513d5f46b24abbe0e465fb947)
- [9Kings-Save-10Kings-Lv99-RU-v1.3.zip (0/64)](https://www.virustotal.com/gui/file/d8d7e7abe3ce34dfe0fb31cb2428a55c00249f9752dd58631f40377ae1247093)

Author: **neoru-droid**
<!-- NEORU_EN_END -->

---

<a id="user-content-ru"></a>

# 9 Kings - «Стол Короля» v1.3 (мод-меню, таблица .CT и сохранение)

Нативное внутриигровое мод-меню (`winhttp.dll`, встроенный переключатель языка `EN / RU` в шапке окна, поддержка Windows, Steam Deck и геймпада `L3 + R3`), таблица Cheat Engine (`.CT`) и стартовое сохранение для одиночной игры **9 Kings** (проверено на Steam `v1.0.5` build `26957174` и GOG `60257171034018028`). В PvP / сетевой игре отключается автоматически.

**[Видео-демо, скриншоты и файлы на витрине](https://neoru-droid.github.io/games/9-kings/)**

Зеркало: [GitHub Releases](https://github.com/neoru-droid/9-kings-mod-ru/releases/latest) · Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/e2c3875c-7774-4746-8ce8-1cc6cbf8458a) · [Telegram @neoru_droid](https://t.me/neoru_droid)

![9 Kings - Стол Короля](docs/screenshots/cover_wide.png)

## Скачать

- **[Видео-демо, инструкция и файлы на витрине](https://neoru-droid.github.io/games/9-kings/)**
- Зеркало архивов: [GitHub Releases](https://github.com/neoru-droid/9-kings-mod-ru/releases/latest)
- Обновления и поддержка: [Boosty](https://boosty.to/cd_tixo/posts/e2c3875c-7774-4746-8ce8-1cc6cbf8458a) · [Telegram @neoru_droid](https://t.me/neoru_droid)

## Возможности v1.3

- **Бесплатные рероллы (цена 0 на всех экранах):** магазин карт, королевские указы, карты и лавка торговца, дипломат, пророк и выбор короля перебрасываются за `0` золота, с чистым откатом при выключении, `Alt+0` или входе в PvP.
- **Архитектор поля 5x5:** открытие отдельных или всех 25 клеток, живой обмен клеток местами (**Обмен клеток**), прямая установка и замена карт на открытой клетке, `+1/-1` уровень, `+5/-5` бойцов, массовый апгрейд поля и очистка клетки.
- **Конструктор руки:** живая полоса текущих карт в руке с удалением `[x]` в 1 клик, очистка руки, каталог из 140 карт с 11 фильтрами королей и 3 сохраняемых пресета руки между забегами.
- **Множители урона и ОЗ армии:** переключение множителей урона и здоровья армии (`1x / 2x / 3x / 5x / 10x`) с чистым откатом по `Alt+0`.
- **145 указов, дипломатия и 10 королей:** применение любого указа в 1 клик, дипломатия `Враг / Союзник`, открытие всех 10 королей (ур. 99) и 81 испытания без тронутых достижений.
- **12 печатей и удобство:** `+100 / +1 000` золота, бессмертие замка и армии, враги 1 ОЗ, бесплатные рероллы, торговец каждый год, скорость `x1..x6`, пресеты `Комфорт / Империя / Сброс`, масштаб `80% / 100% / 125%` (Steam Deck и 4K), бэкап сохранений и откат по `Alt+0`.
- **Таблица `.CT` v1.3 и сохранение:** 4 обратимых скрипта (включая бесплатные рероллы с возвратом цены при отключении) и `9KingsSettings.json` (10 королей ур. 99, 0 достижений).

## Скриншоты из игры

![Стол Короля v1.3: Архитектор поля 5x5, Обмен клеток и множители урона/ОЗ армии](docs/screenshots/mod_board_meadow.png)
![Стол Короля v1.3: Конструктор руки с 3 пресетами и колода 140 карт](docs/screenshots/mod_deck_140.png)
![145 королевских указов на русском, дипломатия королей и открытие 10 королей](docs/screenshots/mod_decrees_diplomacy.png)
![Таблица Cheat Engine на русском поверх 9 Kings](docs/screenshots/ce_live.png)

## Установка

- **Windows (Steam и GOG):** распакуйте `payload\files\winhttp.dll` из `9Kings-ModMenu-RU-v1.3.zip` рядом с `9Kings.exe`. В игре нажмите `F1` (`L3 + R3` на геймпаде). Для удаления просто уберите `winhttp.dll`.
- **Steam Deck / Linux (Proton):** выполните `sh install-steamdeck.sh` и добавьте в параметры запуска Steam: `WINEDLLOVERRIDES="winhttp=n,b" %command%`.
- **Таблица `.CT` и сохранение:** откройте `9Kings_RU_v1.3.CT` в Cheat Engine 7.5+ (`9Kings.exe`); скопируйте `9KingsSettings.json` в `%USERPROFILE%\AppData\LocalLow\SadSocket\9Kings\`.

## VirusTotal

- [9Kings-ModMenu-RU-v1.3.zip (`0/67`)](https://www.virustotal.com/gui/file/47a1e82c71821aa3fabef16d6e4fa8aa5fc983105f73bb261f6173761922722b)
- [9Kings-CheatTable-RU-v1.3.zip (`0/64`)](https://www.virustotal.com/gui/file/8b1d139e38ee2fccab6c4079566272e4b40ae3a87b5fe8a66fee26c2233e7dbc)
- [9Kings_RU_v1.3.CT (`0/61`)](https://www.virustotal.com/gui/file/6ca33c7950de88cf82c4692ead81991bc59ff24513d5f46b24abbe0e465fb947)
- [9Kings-Save-10Kings-Lv99-RU-v1.3.zip (`0/64`)](https://www.virustotal.com/gui/file/d8d7e7abe3ce34dfe0fb31cb2428a55c00249f9752dd58631f40377ae1247093)

Автор: **neoru-droid**

Страница проекта с видео-демо и загрузками: [https://neoru-droid.github.io/games/9-kings/](https://neoru-droid.github.io/games/9-kings/)
