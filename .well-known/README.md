# Каталог `.well-known`

`assetlinks.json` лежит **в корне пользовательского сайта** `serhiigad/serhiigad.github.io`:

```
https://serhiigad.github.io/.well-known/assetlinks.json
```

Причина: приложение `P.S. (Postscript)` — это project site по адресу
`https://serhiigad.github.io/postscript-site/`, а Android для App Link проверяет
Digital Asset Links строго в корне хоста `serhiigad.github.io`. Файл из этого каталога
был бы доступен только по `/postscript-site/.well-known/assetlinks.json` и Android его
бы не увидел.

В корневом `assetlinks.json` указан отпечаток тестовой (debug) подписи, которой подписаны
тестовые APK из GitHub Releases. Перед релизом в Google Play (PS-021) туда нужно добавить
отпечаток Play App Signing. Ключи и `keystore` в репозитории не попадают.

Страница приглашения: <https://serhiigad.github.io/postscript-site/add?code=XXXX-XXXX>
(`../add/index.html`).
