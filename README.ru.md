<div align="center">

<p>
  <a href="README.md">English</a> · <b>Русский</b>
</p>

<h1>nyaaa.moe</h1>

**Ночное меню кафе La Soleil — кошачьи тесты, мини-инструменты и Cloudflare Workers.**

Фронтенд на чистом HTML/CSS/JS отдаётся через Cloudflare Assets, API `/api/*`
работает на Cloudflare Worker, база D1 хранит прогресс и сертификаты няш, а
Groq помогает переводчику говорить по-кошачьи. Заходи, Чокола уже разливает кофе.

[![Live](https://img.shields.io/badge/live-nyaaa.moe-C25E83?style=flat-square)](https://nyaaa.moe/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](wrangler.jsonc)
[![Stack](https://img.shields.io/badge/stack-Vanilla_JS%20·%20Groq-2CA5E0?style=flat-square)](#архитектура)
[![Tests](https://img.shields.io/badge/tests-15_passed-2ea44f?style=flat-square)](#тесты)

<a href="https://nyaaa.moe/">
  <img src="docs/cover.svg" alt="nyaaa.moe — место для кошачьих дел" width="820" />
</a>

<sub><a href="https://nyaaa.moe/"><b>Зайти в кафе</b></a> · <a href="https://nyaaa.moe/quiz.html">Пройти тест</a> · <a href="https://nyaaa.moe/api.html">Посмотреть API</a></sub>

</div>

> [!NOTE]
> `nyaaa.moe` полностью работает на edge-стеке Cloudflare (`Assets` + `Workers`
> + `D1` + встроенные `ratelimits`) без фронтенд-фреймворков. Секреты хранятся в
> Wrangler Secrets (`GROQ_API_KEY`) и локальном `.dev.vars`.

## Содержание

- [Сегодня в меню](#сегодня-в-меню)
- [Архитектура](#архитектура)
- [Открыть кафе локально](#открыть-кафе-локально)
- [Тесты](#тесты)
- [Структура проекта](#структура-проекта)
- [Для тех, кто за стойкой](#для-тех-кто-за-стойкой)

## Сегодня в меню

| Раздел | Что попробовать |
| --- | --- |
| [Кошачьи тесты](https://nyaaa.moe/quiz.html) | Характер, архетипы, головоломка на память и короткие тесты |
| [Как стать няшей](https://nyaaa.moe/guide.html) | Десять шагов с серверным прогрессом и персональный сертификат |
| [Няшки сайта](https://nyaaa.moe/nyashki.html) | Книга обладателей сертификатов с пагинацией в D1 |
| [Кото-погода](https://nyaaa.moe/weather.html) | Прогноз на кошачьем языке |
| [Ня-переводчик](https://nyaaa.moe/translator.html) | Одна фраза, шесть кошачьих голосов через Groq |
| [Ня-метаданные](https://nyaaa.moe/meta.html) | Что браузер рассказывает о тебе |
| [Ня-API](https://nyaaa.moe/api.html) | Мяу-числа и цитаты в JSON |

## Архитектура

```mermaid
flowchart LR
    B["Браузер<br/>HTML · CSS · Vanilla JS"]
    A["Cloudflare Assets<br/>статика dist/"]
    W["Cloudflare Worker<br/>/api/* + Rate Limits"]
    D1[("Cloudflare D1<br/>прогресс и сертификаты")]
    G["Groq API<br/>ня-переводчик"]

    B <--> A
    B <-->|/api/*| W
    W <--> D1
    W -->|серверный секрет| G
```

Три встроенных лимитера защищают `/api/*`:
- `API_LIMIT`: 60 запросов / 60с
- `CERTIFICATE_LIMIT`: 20 запросов / 60с
- `TRANSLATE_LIMIT`: 6 запросов / 60с (проверка same-origin и одна серверная модель)

## Открыть кафе локально

Нужны Node.js и npm. Из корня репозитория:

```bash
npm ci
npx wrangler d1 migrations apply nyaaa-moe --local
npm run dev:cloudflare
```

Открой адрес, который напечатает Wrangler. Для переводчика добавь `GROQ_API_KEY`
в локальный `.dev.vars` — этот файл исключён из Git.

Сборка статики в `dist/` и деплой:

```bash
npm run build
npm run deploy
```

## Тесты

```bash
npm test
```

Прогоняет **15 тестов** через `node --test` и `jsdom`: границы и rate limit для
`/api/nya`, истечение сессий прогресса, валидацию ников, выдачу сертификатов и
пагинацию галереи, проверку админ-токена, сценарии тестов и защиту переводчика
от cross-site вызовов.

## Структура проекта

```text
index.html · quiz.html · guide.html    # Многостраничный фронтенд на чистом JS
nyashki.html · weather.html · api.html # Галерея, погода, метаданные и API
translator.html · certificate.html     # Переводчик на Groq и сертификаты
worker/                                # Cloudflare Worker роутер и работа с D1
migrations/                            # SQLite-миграции D1
test/                                  # Тесты API и интерфейса (node:test + jsdom)
build.mjs · dev.mjs · wrangler.jsonc   # Сборка, локальный сервер и конфиг Worker
netlify/                               # Прежние функции, сохранённые для отката
docs/                                  # Обложка и гайд по деплою
```

## Для тех, кто за стойкой

- [Деплой, секреты и база данных](docs/DEPLOYMENT.md)
- [Сертификаты](CERTIFICATES.md)

---

Сделано [Falkorq](https://github.com/Falkorq) · Личная страница: [falkorq.moe](https://falkorq.moe/)
