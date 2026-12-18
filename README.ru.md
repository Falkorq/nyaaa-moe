<div align="center">

<p>
  <a href="README.md">English</a> · <b>Русский</b>
</p>

<h1>nyaaa.moe</h1>

Ночное меню кафе La Soleil: кошачьи тесты, маленькие инструменты, сертификаты в Cloudflare D1 и переводчик через Groq. Заходи, Чокола уже разливает кофе.

[![Live](https://img.shields.io/badge/live-nyaaa.moe-C25E83?style=flat-square)](https://nyaaa.moe/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](wrangler.jsonc)
[![Tests](https://img.shields.io/badge/tests-15_passed-2ea44f?style=flat-square)](#тесты)

<a href="https://nyaaa.moe/">
  <img src="docs/cover.svg" alt="nyaaa.moe — место для кошачьих дел" width="820" />
</a>

<sub><a href="https://nyaaa.moe/"><b>Зайти в кафе</b></a> · <a href="https://nyaaa.moe/quiz.html">Пройти тест</a> · <a href="https://nyaaa.moe/api.html">API</a></sub>

</div>

## Сегодня в меню

| Раздел | Что попробовать |
| --- | --- |
| [Кошачьи тесты](https://nyaaa.moe/quiz.html) | Характер, архетипы, головоломка на память и короткие тесты |
| [Как стать няшей](https://nyaaa.moe/guide.html) | Десять шагов с серверной проверкой прогресса и персональный сертификат |
| [Няшки сайта](https://nyaaa.moe/nyashki.html) | Книга обладателей сертификатов с пагинацией в D1 |
| [Кото-погода](https://nyaaa.moe/weather.html) | Прогноз на кошачьем языке |
| [Ня-переводчик](https://nyaaa.moe/translator.html) | Одна фраза, шесть кошачьих голосов через Groq |
| [Ня-метаданные](https://nyaaa.moe/meta.html) | Что браузер рассказывает о тебе |
| [Ня-API](https://nyaaa.moe/api.html) | Мяу-числа и цитаты в JSON |

## Под капотом

Чистый HTML, CSS и vanilla JavaScript отдаются через Cloudflare Assets. Cloudflare Worker обслуживает `/api/*` со встроенными лимитами (`API_LIMIT` 60/мин, `CERTIFICATE_LIMIT` 20/мин, `TRANSLATE_LIMIT` 6/мин), D1 хранит прогресс и сертификаты, а Groq переводит фразы с серверным ключом `GROQ_API_KEY`.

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
    W -->|GROQ_API_KEY| G
```

## Открыть кафе локально

```bash
npm ci
npx wrangler d1 migrations apply nyaaa-moe --local
npm run dev:cloudflare
```

Для переводчика добавь `GROQ_API_KEY` в локальный `.dev.vars` (исключён из Git).

```bash
npm run build   # сборка dist/
npm run deploy  # деплой в Cloudflare
```

## Тесты

```bash
npm test
```

Прогоняет 15 тестов через `node --test` и `jsdom`: границы и rate limit для `/api/nya`, истечение сессий прогресса, валидация ников, выдача сертификатов и пагинация, токен модерации, сценарии тестов и same-origin защита переводчика.

## Документация

- [Деплой, секреты и база данных](docs/DEPLOYMENT.md)
- [Сертификаты](CERTIFICATES.md)

---

Сделано [Falkorq](https://github.com/Falkorq) · [falkorq.moe](https://falkorq.moe/)
