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
| Приглашение (PS-049) | <https://serhiigad.github.io/postscript-site/add?code=XXXX-XXXX> | `add/index.html` |
| Место под Digital Asset Links (PS-049) | <https://serhiigad.github.io/postscript-site/.well-known/> | `.well-known/README.md`; сам `assetlinks.json` — в корне `serhiigad.github.io` |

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
│   └── index.html             # страница-приглашение /add?code=... (PS-049, один встроенный скрипт)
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

- Только статика: HTML + CSS + один SVG. **Без внешних запросов, шрифтов, CDN, счётчиков,
  аналитики, cookie, форм и сторонних скриптов.** Исключение — один встроенный (inline) скрипт
  на странице `/add` (PS-049): он читает `code` из адресной строки, нормализует и проверяет
  алфавит, показывает код и копирует его в буфер обмена. Скрипт не делает сетевых запросов,
  не пишет в хранилище и не отправляет заявку; при отключённом JS работает ручная инструкция.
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

- `add/index.html` (PS-049, 28.12.2026) — готовая страница-приглашение: читает `code` из
  query-строки, нормализует (регистр, пробелы, дефис) и проверяет алфавит
  `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`, показывает код `XXXX-XXXX`, кнопку «Скопировать код»
  и инструкцию «P.S. → Друзья → Добавить друга»; битая/пустая ссылка — понятная ошибка
  и ручная инструкция. Без аналитики, cookie и внешних запросов; в meta/OG нет кода.
  Ссылка на Play — заглушка «Скоро в Google Play» до PS-021.
- `assetlinks.json` лежит **не здесь**, а в корне пользовательского сайта
  `serhiigad/serhiigad.github.io` → `https://serhiigad.github.io/.well-known/assetlinks.json`
  (Android для хоста `serhiigad.github.io` проверяет только корень хоста). В каталоге
  `.well-known/` этого репозитория — только пояснение.
- `postscript://add?code=...` остаётся совместимым fallback; «Поделиться» и QR в приложении
  используют HTTPS-ссылку `https://serhiigad.github.io/postscript-site/add?code=XXXX-XXXX`.

## Связанные документы основного репозитория

- `README.md`, `tasks/PS-020.md` — в приватном репозитории `serhiigad/Postscript`.
- `PsLinks.kt` — адреса документов в приложении.
- `ТЗ_часть_4_релиз_и_развитие.md`, §3 — состав сайта (REL-03, REL-04, REL-06).

## English pages (PS-056)

- `/en/`, `/en/how-it-works/`, `/en/privacy/`, `/en/terms/`, `/en/delete-account/`, `/en/add/` — English versions; Russian pages link to them and back.
