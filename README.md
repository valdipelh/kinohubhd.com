# <div align="center">🎬 KinoHubHD</div>

<div align="center">

Каталог фильмов и сериалов с подборками и площадками просмотра · статический сайт на **Astro 6** (SSG) · ~20 000 страниц

[![Astro](https://img.shields.io/badge/Astro-6.1-FF5D01?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![Node](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Build: static](https://img.shields.io/badge/build-SSG%20static-333?style=for-the-badge)](https://docs.astro.build/en/reference/configuration-reference/#output)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![Russian](https://img.shields.io/badge/lang-Russian-ff69b4?style=for-the-badge)](README.md)

</div>

---

## 📊 Цифры проекта

| Показатель | Значение |
|---|---:|
| Фильмов в каталоге | 12 385 |
| Сериалов в каталоге | 8 477 |
| Итого контента | ~20 862 единицы |
| Тематических подборок | 82 |
| Генераций страниц (SSG) | ~19 800 |
| Время сборки | ~30 сек |
| Логотипов площадок | 31 |
| Верстка | тёмная тема, 0 JS на рендере |

---

## 🏗️ Архитектура

```mermaid
flowchart TB
    subgraph DATA["📦 Данные (локально)"]
        A[movies.csv · 12 385 фильмов]
        B[serials.csv · 8 477 сериалов]
        C[collections.csv · 82 подборки]
    end

    subgraph BUILD["🔧 Сборка Astro 6 (SSG)"]
        D[src/utils/data.ts · парсер CSV]
        E[src/pages/ · маршруты: фильмы, сериалы, подборки]
        F[src/styles/global.css · тёмная тема]
        G[src/components/ · карточки, платформы, пагинация]
    end

    subgraph OUTPUT["📤 Результат"]
        H[dist/ · ~19 800 HTML-страниц]
        I[sitemap-index.xml · для поисковиков]
    end

    subgraph DEPLOY["🚀 Доставка (локально, не в репо)"]
        J[deploy.sh · rsync по SSH]
        K[redirects-nginx.conf · редиректы на сервере]
    end

    A & B & C --> D
    D & E & F & G --> H
    H --> I
    H -.-> J
    J -.-> K
    style DATA fill:#1f2937,stroke:#4b5563,color:#fff
    style BUILD fill:#0e7490,stroke:#155e75,color:#fff
    style OUTPUT fill:#064e3b,stroke:#065f46,color:#fff
    style DEPLOY fill:#451a03,stroke:#78350f,color:#fff
```

---

## 🗺️ Структура сайта

```mermaid
graph TD
    HOME[(/ — главная)] --> MOVIES[/movies/ · каталог фильмов]
    HOME --> SERIALS[/serials/ · каталог сериалов]
    HOME --> COLLECTIONS[/collections/ · подборки]
    HOME --> PLATFORMS[/platforms/ · где смотреть]
    HOME --> HOWFILM[/how-to-find-film/]
    HOME --> HOWSERIES[/how-to-find-series/]
    HOME --> SAKHTV[/sakhtv/ · инструкции]
    HOME --> SERIESCAST[/seriescast/ · инструкции]

    MOVIES --> MOVIE_SLUG[/movies/[slug]/ · карточка фильма]
    MOVIES --> MOVIE_PAGE[/movies/[page]/ · пагинация]

    SERIALS --> SERIAL_SLUG[/serials/[slug]/ · карточка сериала]
    SERIALS --> SERIAL_PAGE[/serials/[page]/ · пагинация]

    COLLECTIONS --> COLLECTION_SLUG[/collections/[slug]/ · подборка]

    MOVIE_SLUG -.-> WATCH[площадки просмотра · WatchLinks]
    SERIAL_SLUG -.-> WATCH
    COLLECTION_SLUG -.-> WATCH

    style HOME fill:#111827,stroke:#374151,color:#fff
    style MOVIES fill:#1e3a8a,stroke:#1e40af,color:#fff
    style SERIALS fill:#7c3aed,stroke:#6d28d9,color:#fff
    style COLLECTIONS fill:#047857,stroke:#065f46,color:#fff
    style PLATFORMS fill:#b45309,stroke:#92400e,color:#fff
```

### Дерево репозитория

```
kinohubhd.com/
├── .github/                # CI, шаблоны PR/Issues
├── .astro/                 # кэш сборки (игнорируется)
├── dist/                   # готовая сборка (игнорируется)
├── node_modules/           # зависимости (игнорируется)
├── data/                   # 📊 контент: CSV-базы фильмов и подборок
│   ├── movies.csv          # 12 385 фильмов (рейтинги, постеры, описания)
│   ├── serials.csv         # 8 477 сериалов
│   └── collections.csv     # 82 подборки (2 745 связей с контентом)
├── public/                 # 🖼️ статика
│   ├── logo/               # 31 логотип стримингов
│   ├── pic/                # скриншоты
│   ├── seriescast/         # материалы SeriesCast
│   ├── favicon.svg
│   ├── og-default.png
│   └── robots.txt
├── src/
│   ├── pages/              # маршруты Astro (страницы)
│   ├── components/         # MovieCard, PlatformCard, WatchLinks, Comments…
│   ├── layouts/            # BaseLayout.astro (общая обёртка)
│   ├── styles/             # global.css (тёмная тема)
│   └── utils/              # data.ts (парсер CSV, генерация ссылок)
├── astro.config.mjs        # конфиг Astro, sitemap, сжатие HTML/CSS
├── package.json
├── tsconfig.json
├── deploy.sh               # 🔒 деплой по SSH — не попадает в репозиторий
├── redirects-nginx.conf    # 🔒 редиректы сервера — не попадает в репозиторий
└── README.md
```

> 🔒 `deploy.sh` и `redirects-nginx.conf` содержат IP сервера, SSH-параметры и пути к сайту — они **защищены `.gitignore` и не попадают в git**. Подробнее: раздел «Безопасность».

---

## 🛠️ Стек технологий

| Слой | Инструмент | Зачем |
|---|---|---|
| Фреймворк | Astro 6.1 | Генерация статических страниц (SSG) |
| Сборка | Vite + lightningcss | Мгновенная минификация CSS |
| Интеграция | @astrojs/sitemap | XML-карта сайта для SEO |
| Язык стилей | CSS (ручной) | Тёмная тема, адаптив, ни фреймворков |
| Данные | CSV → TypeScript парсер | 20 000+ записей без базы данных |
| Хостинг | Статический хостинг / VPS | rsync по SSH, только HTML |

### Доступные команды

```bash
# Установка зависимостей
npm install

# Режим разработки (http://localhost:4321)
npm run dev

# Сборка в dist/ (~30 сек, ~19 800 страниц)
npm run build

# Предпросмотр продакшн-сборки локально
npm run preview

# Помощь по Astro
npx astro
```

---

## 🚀 Деплой (локально)

```mermaid
flowchart LR
    START([Запуск ./deploy.sh]) --> CHECK{SSH соединение}
    CHECK -->|ОК| BUILD[npm run build]
    CHECK -->|Fail| STOP[❌ Ошибка ключа SSH]
    BUILD --> DIST{проверить dist/}
    DIST --> RSYNC[rsync → сервер по SSH]
    RSYNC --> SYNC404[скопировать 404.html в document_errors/]
    SYNC404 --> SITEMAP[проверить sitemap на боевых]
    SITEMAP --> DONE[✅ Деплой завершён]

    style START fill:#111827,color:#fff
    style BUILD fill:#0e7490,color:#fff
    style RSYNC fill:#047857,color:#fff
    style DONE fill:#065f46,color:#fff
    style STOP fill:#7f1d1d,color:#fff
```

Режимы запуска скрипта:

| Флаг | Действие |
|---|---|
| `./deploy.sh` | полная сборка + деплой |
| `./deploy.sh --dry-run` | пробный прогон без записи |
| `./deploy.sh --no-build` | деплой уже собранного `dist/` |
| `./deploy.sh --no-delete` | не удалять старые файлы на сервере |
| `./deploy.sh --check` | только проверка SSH-соединения |
| `SSH_PORT=2222 ./deploy.sh` | нестандартный порт SSH |

> Доступ работает по **SSH-ключу** (BatchMode). Пароли нигде не хранятся. Параметры сервера (пользователь, хост, путь, порт) находятся в `deploy.sh` — файл защищён `.gitignore`.

---

## ⚡ Производительность и SEO

- **SSG** — нулевой JS на рендере, чистый HTML
- **`inlineStylesheets: 'always'`** — CSS инлайнится в `<head>`
- **`compressHTML`** + **lightningcss** — сжатие HTML и CSS
- **`loading="lazy"`** на постерах, `loading="lazy"` на главных изображениях
- Единообразные URL с завершающим слешем (canonical, sitemap, внутренние ссылки)
- Sitemap: `https://kinohubhd.com/sitemap-index.xml`
- Robots: `public/robots.txt` с ссылкой на sitemap

---

## 📊 Схема данных (CSV)

### movies.csv / serials.csv

| Поле | Описание |
|---|---|
| `id` | Внутренний идентификатор |
| `url` | ЧПУ страницы, например `/movie/4321-2010/` |
| `ru_title` | Русское название |
| `origin_title` / `ename` | Оригинальное название |
| `kp_id` | ID Кинопоиска |
| `kp_rating` | Рейтинг Кинопоиска |
| `imdb_id` | ID IMDb |
| `imdb_rating` | Рейтинг IMDb |
| `tmdb_id` | ID TMDb |
| `poster` | URL постера |
| `backdrop` | URL фона |
| `overview` | Описание |

### collections.csv

| Поле | Описание |
|---|---|
| `id` | ID строки связи |
| `collection_title` | Название подборки (82 уникальных) |
| `content_type` | `movie` или `serial` |
| `content_id` | ID фильма/сериала из каталога |

---

## 🎨 Палитра и стиль

| Элемент | Значение | Назначение |
|---|---|---|
| Фон | `#0f172a` ( slate-900 ) | Тёмная тема по умолчанию |
| Акцент | `#38bdf8` ( sky-400 ) | Кнопки, ссылки, активные состояния |
| Текст | `#f1f5f9` ( slate-100 ) | Основной контент |
| Мутный текст | `#94a3b8` ( slate-400 ) | Вспомогательная информация |
| Границы | `#334155` ( slate-700 ) | Карточки, разделители |

---

## 🤝 Как внести вклад

1. Сделайте форк репозитория.
2. Создайте ветку: `git checkout -b feature/название`.
3. Внесите изменения в данные (`data/*.csv`) или код (`src/`).
4. Проверьте сборку: `npm run build`.
5. Отправьте Pull Request.

> 🔒 Файлы `deploy.sh`, `redirects-nginx.conf` и любые `.env` добавьте в `.gitignore` — они не должны попадать в репозиторий.

---

## 📄 Лицензия

Распространяется под лицензией [MIT](LICENSE).

---

<div align="center">

Сделано с ❤️ на [Astro](https://astro.build/)

[Кинокатолог](https://kinohubhd.com) · [Подборки](/collections/) · [Площадки просмотра](/platforms/)

</div>
