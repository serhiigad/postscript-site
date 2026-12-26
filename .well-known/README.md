# Каталог `.well-known`

Здесь в **PS-049** появится файл `assetlinks.json` для HTTPS App Link (Digital Asset Links).

## Важно для project site

Сайт сейчас размещён как project site GitHub Pages по адресу
`https://serhiigad.github.io/postscript-site/`. Поэтому файл из этого каталога будет
доступен по пути:

```
https://serhiigad.github.io/postscript-site/.well-known/assetlinks.json
```

Но Android проверяет Digital Asset Links для хоста `serhiigad.github.io` строго в корне
домена:

```
https://serhiigad.github.io/.well-known/assetlinks.json
```

Этот путь относится к пользовательскому сайту `serhiigad.github.io`, а не к репозиторию
`postscript-site`. Чтобы App Link заработал, в PS-049 нужно одно из решений (согласовать
с заказчиком):

1. подключить отдельный домен (custom domain) к `postscript-site` и разместить
   `.well-known/assetlinks.json` в его корне; или
2. добавить `assetlinks.json` в корень пользовательского сайта `serhiigad.github.io`
   (не затрагивая другие проекты и только по согласованию); или
3. временно оставить `postscript://add?code=...` как основной механизм, а HTTPS-лендинг
   `/add?code=...` использовать без App Link.

Не добавляйте сюда `assetlinks.json` с фиктивными или тестовыми отпечатками:
до PS-025/PS-049 файл не должен создавать ложное впечатление, что App Link настроен.

До PS-049 каталог содержит только этот README и служит местом под будущий файл.
