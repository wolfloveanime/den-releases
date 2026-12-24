# Схема `index.json` v2 и переход на неё

`index.json` в `wolfloveanime/den-releases` — публичный манифест приложений для
клиента `den`. Формат v2 расширяет старую плоскую схему каналами, историей,
иконками и метаданными приложения. Старые поля верхнего уровня сохранены как
зеркало `channels.stable.latest`, поэтому старые версии `den` продолжают
работать.

## Корневые поля

| Поле | Тип | Описание |
| --- | --- | --- |
| `schemaVersion` | `2` | Версия схемы. |
| `updatedAt` | строка | Время последнего обновления, ISO-8601 UTC (`YYYY-MM-DDTHH:MM:SSZ`). |
| `apps` | объект | Ключ — `packageName` приложения. |

## Поля `apps[packageName]`

| Поле | Тип | Описание |
| --- | --- | --- |
| `name` | строка | Человеческое название приложения. |
| `summary` | строка | Короткое описание в одну строку. |
| `iconUrl` | строка | Прямая raw-ссылка `https://raw.githubusercontent.com/wolfloveanime/den-releases/main/icons/<packageName>.png`. |
| `defaultChannel` | `"stable"` \| `"beta"` | Канал по умолчанию. |
| `channels` | объект | Ключи `stable` и `beta`; у каждого `latest` (объект релиза или `null`) и `history` (до 3 прошлых релизов, от нового к старому). |
| `tag`, `versionCode`, `versionName`, `apkUrl`, `sha256` | — | Дубликат `channels.stable.latest` для обратной совместимости со старым `den`. |

## Объект релиза

```json
{
  "tag": "v1.2.3",
  "versionCode": 42,
  "versionName": "1.2.3",
  "apkUrl": "https://github.com/wolfloveanime/den-releases/releases/download/v1.2.3/app-release.apk",
  "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
  "sizeBytes": 12345678,
  "publishedAt": "2026-01-01T12:00:00Z",
  "minSdk": 26,
  "changelog": ["Первое изменение", "Второе изменение"]
}
```

- `sha256` — ровно 64 hex-символа в нижнем регистре.
- `sizeBytes`, `publishedAt`, `minSdk` могут быть `null`.
- `changelog` — от 0 до 5 коротких непустых строк.
- `apkUrl` ведёт на публичный ассет релиза и начинается с `https://github.com/`.
- В `index.json` и `client_payload` не должно быть имён закрытых репозиториев,
  токенов, ссылок на workflow-раны и внутренних путей.

## Как публиковать релиз (чек-лист для другого проекта)

1. Добавить в корень закрытого репозитория `app-meta.json`:

   ```json
   {
     "name": "Моё приложение",
     "summary": "Короткое описание",
     "defaultChannel": "stable",
     "iconPath": "icon.png"
   }
   ```

   `icon.png` — PNG-иконка в репозитории (путь можно указать в `iconPath` или
   `icon`).

2. После сборки подписанного release APK прочитать факты через
   `aapt2 dump badging`: `packageName`, `versionName`, `versionCode`, `minSdk`.
   Отдельно посчитать `sizeBytes` (`wc -c`) и `sha256` (`sha256sum`).
3. Опубликовать APK в `wolfloveanime/den-releases` в релиз с тегом `tag`.
   Если иконка изменилась — обновить `icons/<packageName>.png` в ветке `main`.
4. Сформировать список изменений из тела релиза или `CHANGELOG.md`: только
   непустые строки, максимум 5.
5. Отправить `repository_dispatch` в `wolfloveanime/den-releases`:

   ```json
   {
     "event_type": "update-index",
     "client_payload": {
       "packageName": "com.example.app",
       "channel": "stable",
       "name": "Моё приложение",
       "summary": "Короткое описание",
       "iconUrl": "https://raw.githubusercontent.com/wolfloveanime/den-releases/main/icons/com.example.app.png",
       "defaultChannel": "stable",
       "release": {
         "tag": "v1.2.3",
         "versionCode": 42,
         "versionName": "1.2.3",
         "apkUrl": "https://github.com/wolfloveanime/den-releases/releases/download/v1.2.3/app-release.apk",
         "sha256": "0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef",
         "sizeBytes": 12345678,
         "publishedAt": "2026-01-01T12:00:00Z",
         "minSdk": 26,
         "changelog": ["Первое изменение"]
       }
     }
   }
   ```

   Пример отправки через `gh`:

   ```shell
   gh api repos/wolfloveanime/den-releases/dispatches --input payload.json
   ```

Receiver `.github/workflows/update-index.yml` сам проверит поля, отбросит
даунгрейд/дубли (`versionCode <= текущего`), сдвинет историю (до 3 записей),
обновит зеркало `stable` и атомарно запишет `index.json` только при наличии
diff.

## Что делает receiver

- Очередь: `concurrency: group: update-index`, `cancel-in-progress: false`.
- Валидация: обязательные поля, положительные `versionCode`/`sizeBytes`,
  `sha256` из 64 hex в нижнем регистре, `channel`/`defaultChannel` только
  `stable`/`beta`, `apkUrl` с префиксом `https://github.com/`.
- Защита от даунгрейда и дублей: при `latest.versionCode >= incoming` шаг
  завершается без ошибки и без перезаписи.
- Ротация истории и зеркало `stable`.
- Атомарная запись: `index.json.tmp` → проверка JSON → `os.replace` →
  коммит только при diff.

## Переход существующих проектов

Старые workflow, которые отправляют `app-released` с плоскими полями, нужно
перевести на `update-index` с вложенным объектом `release` и `app-meta.json`.
До перевода их события не обновляют индекс v2. Если нужно сохранить старый
поток на время миграции, можно временно поддержать `app-released` в receiver,
но публикация через новый формат предпочтительнее.
