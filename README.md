# Block Strike — обновления через интернет

Бесплатный публичный канал обновлений для Block Strike 6.1.4.  
Radmin и локальный сервер не нужны.

## Скачать

- [BlockStrikeLauncher.exe](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/BlockStrikeLauncher.exe) — лаунчер (68 КБ)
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
| 6.1.4 | Photon Cloud онлайн, исправленные таб, AWP, BlockParty, анимации; лаунчер с обновлениями через интернет. |

## Проверка целостности

Точные SHA-256 и размер для текущей версии — в `manifest.json`.
Лаунчер откажется ставить пакет, если хеш не совпал.
