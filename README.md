# Block Strike — обновления через интернет

Бесплатный публичный канал обновлений для Block Strike 6.2.1.  
Radmin и локальный сервер не нужны.

## Скачать

- [BlockStrikeLauncher.exe](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/BlockStrikeLauncher.exe) — лаунчер (68 КБ)
- [BlockStrikeMaster.exe](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/BlockStrikeMaster.exe) — отдельный мастер публикации для владельца (нужен `gh auth login`)
- [Все релизы](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest)
- [manifest.json](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/manifest.json)

Запусти `BlockStrikeLauncher.exe`. Он сам проверит GitHub Releases.
Если игры ещё нет — скачает и установит её в подпапку `Game`.
Если игра уже есть рядом с лаунчером — обновит только изменившиеся файлы,
не трогая `Profiles`, `launcher.ini` и сам лаунчер.

## Как работает

- `manifest.json` в последнем Release содержит version, url, sha256, size, notes.
- Лаунчер забирает `releases/latest/download/manifest.json`, сверяет версию,
  скачивает ZIP-пакет, проверяет SHA-256 и распаковывает его.
- Пакеты собираются мастером публикации в лаунчере:
  НАСТРОЙКИ → ОТКРЫТЬ МАСТЕР ПУБЛИКАЦИИ.
- Нужен GitHub CLI (`gh`) и `gh auth login`.
- Обновления проверяются только по HTTPS; пароль/токен GitHub в лаунчере
  не хранится — мастер использует уже авторизованный `gh`.

## Версии

| Версия | Что внутри |
|---|---|
| 6.2.1 | AWP scope LateUpdate-синхронизация; спектейт 1:1 через CameraFirstPerson по V; Escape в спектейте; настраиваемые раунды в окне сервера; нож Hunger Games — выбранный игроком. |
| 6.2.0 | Неуязвимость на спавне только стоя; явный показ/скрытие AWP-прицела; полный инвентарь всем; зеркало профилей в %USERPROFILE%\BlockStrike Accounts; F9-скинчейнджер отключён. |
| 6.1.8 | CS-style Shift walk (0.5 скорости, без шагов) и наблюдение за игроком от 1-го/3-го лица по V. |
| 6.1.7 | TNT Run: 10 ярких цветных этажей, убраны стены и лава, шаг между этажами 7 (6 блоков пустоты); свой цветовой шейдер. |
| 6.1.6 | TNT Run: 10 разноцветных этажей внизу, убраны стены и лава, этажи видны через проломы; все блоки этажа одной цвета. |
| 6.1.5 | TNT Run (10 этажей, 7320 блоков), профили/скины вне папки игры, сохранение скинов сразу, отдельные BlockStrikeLauncher и BlockStrikeMaster. |
| 6.1.4 | Photon Cloud онлайн, исправленные таб, AWP, BlockParty, анимации; лаунчер с обновлениями через интернет. |

Скины и профили больше не лежат в папке игры: они перенесены в
`%USERPROFILE%\AppData\LocalLow\Rexet Studio\Block Strike\Profiles`.
Обновление и новая установка их не удаляют; старый профиль копируется
автоматически при первом запуске.

## Проверка целостности

Точные SHA-256 и размер для текущей версии — в `manifest.json`.
Лаунчер откажется ставить пакет, если хеш не совпал.
