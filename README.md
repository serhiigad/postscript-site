# postscript-site

Публичный статический сайт приложения **P.S. (Postscript)** — Политика конфиденциальности,
Условия использования, удаление аккаунта, «Как это работает» и лендинг.

- **Сайт:** <https://serhiigad.github.io/postscript-site/>
- **Репозиторий:** <https://github.com/serhiigad/postscript-site>
- **Приложение:** P.S. (Postscript), `com.serhiigad.postscript` (Android)
- **Разработчик:** Serhii Gad
- **Поддержка:** <serhiigad@gmail.com>

## Адреса страниц

| Страница | URL | Файл |
|---|---|---|
| Лендинг | <https://serhiigad.github.io/postscript-site/> | `index.html` |
| Как это работает | <https://serhiigad.github.io/postscript-site/how-it-works/> | `how-it-works/index.html` |
| Политика конфиденциальности | <https://serhiigad.github.io/postscript-site/privacy/> | `privacy/index.html` |
| Условия использования | <https://serhiigad.github.io/postscript-site/terms/> | `terms/index.html` |
| Удаление аккаунта | <https://serhiigad.github.io/postscript-site/delete-account/> | `delete-account/index.html` |
| Приглашение (заготовка PS-049) | <https://serhiigad.github.io/postscript-site/add/> | `add/index.html` |
| Место под Digital Asset Links (PS-049) | <https://serhiigad.github.io/postscript-site/.well-known/> | `.well-known/README.md` |

В приложении (`PsLinks.kt`) используются адреса без завершающего слеша:
`https://serhiigad.github.io/postscript-site/privacy`, `.../terms`, `.../delete-account` —
GitHub Pages перенаправляет их на версии со слешем.

## Структура

```
.
├── .nojekyll                  # отключить Jekyll, отдавать файлы как есть (включая .well-known)
├── .well-known/
│   └── README.md              # место под assetlinks.json; см. раздел «PS-049»
├── 404.html                   # страница 404 для GitHub Pages
├── add/
│   └── index.html             # заготовка страницы-приглашения /add?code=... (PS-049)
├── assets/
│   ├── icon.svg               # иконка P.S. (SVG, без внешних запросов)
│   └── style.css              # общие стили: тёмная/светлая тема, без внешних шрифтов
├── delete-account/index.html  # удаление аккаунта (REL-06)
├── how-it-works/index.html    # «Как это работает»
├── index.html                 # лендинг
├── privacy/index.html         # Политика конфиденциальности (REL-03)
└── terms/index.html           # Условия использования (REL-04)
```

Чистые URL вида `/privacy/` получаются за счёт каталогов с `index.html`.
Все внутренние ссылки относительные, чтобы сайт работал и в подпути `/postscript-site/`,
и при локальном просмотре. Исключение — `404.html`: её ссылки начинаются с `/postscript-site/`,
потому что GitHub Pages отдаёт её для любого несуществующего пути.

## Правила сайта

- Только статика: HTML + CSS + один SVG. **Без JavaScript, внешних шрифтов, CDN, счётчиков,
  аналитики, cookie, форм и сторонних запросов.**
- Никаких секретов, токенов, keystore, `google-services.json`, отпечатков сертификатов,
  персональных данных и реальных писем в репозитории.
- Тексты и палитра согласованы с дизайн-системой приложения: тёмная тема по умолчанию,
  светлая — через `prefers-color-scheme: light`; accent `#4C8DFF`, danger `#E0524A`.
- Язык сайта — русский (`lang="ru"`); английская версия — позже.
- Тексты документов должны честно отражать текущую версию приложения: в MVP письма хранятся
  на сервере в открытом виде (без E2E), P.S. — не завещание, не экстренная помощь,
  не узнаёт о смерти, доставка зависит от дружбы и работы сервиса, 18+.

## Публикация на GitHub Pages

- Репозиторий публичный: `serhiigad/postscript-site`.
- Источник Pages: ветка `main`, каталог `/` (Deploy from a branch).
- Публикация происходит автоматически после пуша в `main`; обычно сборка занимает
  меньше минуты. Статус сборки: <https://github.com/serhiigad/postscript-site/actions>.
- Свойства content-type и редиректы обеспечивает GitHub Pages; `.nojekyll` нужен, чтобы
  каталоги и dotfiles (`.well-known`) отдавались без обработки Jekyll.

Проверка после публикации (HTTPS, без входа, ожидается `200`):

```powershell
foreach ($p in @('', 'how-it-works/', 'privacy/', 'terms/', 'delete-account/', 'add/')) {
  $r = Invoke-WebRequest -UseBasicParsing -Uri "https://serhiigad.github.io/postscript-site/$p"
  "$($r.StatusCode) https://serhiigad.github.io/postscript-site/$p"
}
```

Проверить, что редиректы без слеша работают (`301`/`302` → `200`):

```powershell
foreach ($p in @('privacy', 'terms', 'delete-account')) {
  $r = Invoke-WebRequest -UseBasicParsing -MaximumRedirection 5 -Uri "https://serhiigad.github.io/postscript-site/$p"
  "$($r.StatusCode) $($r.BaseResponse.ResponseUri)"
}
```

## Как обновлять тексты

1. Отредактируйте нужный `index.html` в каталоге страницы.
2. Обновите дату редакции в шапке документа, в подвале и в `README.md`/`tasks/PS-020.md`.
3. Проверьте локально: откройте `index.html` в браузере или поднимите простой статический сервер:

   ```powershell
   python -m http.server 8080
   # http://localhost:8080/  (из папки репозитория)
   ```

4. Убедитесь, что нет внешних запросов (шрифты, скрипты, картинки) и запрещённых данных.
5. Закоммитьте в `main` и дождитесь публикации GitHub Pages.

При изменении данных, которые обрабатывает приложение, обновляйте **и** `privacy/index.html`,
**и** `delete-account/index.html`, **и** Data Safety в Play Console (PS-021). Например:
- события аналитики и их параметры — из `AnalyticsContract` (PS-019);
- удаление аккаунта — по `FirebaseAccountDeletionRepository` (PS-018);
- будущие функции: псевдонимы и список спама (PS-045/046), настройки push и тихие часы (PS-050) —
  в Политике уже предусмотрены общие формулировки, при реализации их нужно уточнить.

## Заглушки и будущие задачи

### Ссылка на Google Play (PS-021)

На лендинге сейчас заглушка «Скоро в Google Play» (`span.play-soon`), без ссылки.
После публикации приложения в Google Play замените её на ссылку вида
`https://play.google.com/store/apps/details?id=com.serhiigad.postscript` в `index.html`
(и добавьте ссылку на страницу приглашения в PS-049).

### `/add?code=...` и `.well-known/assetlinks.json` (PS-049, D-043)

- `add/index.html` — заготовка без скриптов и без чтения кода. В PS-049 здесь появится
  статическая страница, которая читает `code` из query-строки, нормализует его, проверяет
  алфавит `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, показывает код и кнопку «Скопировать», не собирает
  данные и не отправляет заявку автоматически. Ссылка на Play — после PS-021.
- `.well-known/` — место под `assetlinks.json` для HTTPS App Link.

**Важное ограничение project site.** Сайт живёт по пути `/postscript-site/`, поэтому файл
`.well-known/assetlinks.json` из этого репозитория будет доступен по адресу
`https://serhiigad.github.io/postscript-site/.well-known/assetlinks.json`. Но Android для
App Link проверяет `https://serhiigad.github.io/.well-known/assetlinks.json` — строго в корне
хоста. Это корень пользовательского сайта `serhiigad.github.io`, а не `postscript-site`.
Варианты для PS-049 (решить с заказчиком):

1. подключить отдельный домен к `postscript-site` и положить `assetlinks.json` в его корень;
2. добавить файл в корень репозитория `serhiigad.github.io` (не затрагивая чужие проекты,
   только по согласованию);
3. оставить `postscript://add?code=...` как основной fallback, а HTTPS-лендинг использовать
   без App Link.

Не коммитить в репозиторий keystore, `google-services.json` и временные токены; отпечаток
сертификата для `assetlinks.json` согласуется в PS-025/PS-049.

## Связанные документы основного репозитория

- `README.md`, `tasks/PS-020.md` — в приватном репозитории `serhiigad/Postscript`.
- `PsLinks.kt` — адреса документов в приложении.
- `ТЗ_часть_4_релиз_и_развитие.md`, §3 — состав сайта (REL-03, REL-04, REL-06).
