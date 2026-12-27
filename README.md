# Block Strike — обновления через интернет

Публичный канал обновлений Block Strike. Radmin и локальный сервер не нужны.

## Скачать

- [BlockStrikeLauncher.exe](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/BlockStrikeLauncher.exe) — лаунчер
- [BlockStrikeMaster.exe](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/BlockStrikeMaster.exe) — мастер публикации для владельца (нужен `gh auth login`)
- [Все релизы](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest)
- [manifest.json](https://github.com/TrentObambl4/BlockStrike-Updates/releases/latest/download/manifest.json)

Запусти `BlockStrikeLauncher.exe`. Он сам проверит GitHub Releases.
Если игры ещё нет — скачает и установит её в подпапку `Game`.
Если игра уже есть рядом с лаунчером — обновит файлы игры, не трогая
`Profiles`, `launcher.ini` и сам лаунчер.

## Как работает

- `manifest.json` в последнем Release содержит version, url, sha256 и size.
- Лаунчер забирает `releases/latest/download/manifest.json`, сверяет версию,
  скачивает ZIP-пакет, проверяет SHA-256 и распаковывает его.
- Обновления проверяются по HTTPS. Пароль или токен GitHub в лаунчере
  не хранится — мастер использует уже авторизованный `gh`.

Скины и профили хранятся в
`%USERPROFILE%\AppData\LocalLow\Rexet Studio\Block Strike\Profiles`.
Установка и обновление игры их не удаляют; старый профиль копируется
автоматически при первом запуске.

## Проверка целостности

Точные SHA-256 и размер текущей версии — в `manifest.json`.
Лаунчер откажется ставить пакет, если хеш не совпал.
