<div align="center">

<p>
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<h1>nyaaa.moe</h1>

La Soleil night cafe: catgirl quizzes, small web tools, certificates in Cloudflare D1, and a Groq cat-voice translator.

[![Live](https://img.shields.io/badge/live-nyaaa.moe-C25E83?style=flat-square)](https://nyaaa.moe/)
[![Cloudflare](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](wrangler.jsonc)
[![Tests](https://img.shields.io/badge/tests-15_passed-2ea44f?style=flat-square)](#tests)

<a href="https://nyaaa.moe/">
  <img src="docs/cover.svg" alt="nyaaa.moe cover" width="820" />
</a>

<sub><a href="https://nyaaa.moe/"><b>Enter the cafe</b></a> · <a href="https://nyaaa.moe/quiz.html">Take a quiz</a> · <a href="https://nyaaa.moe/api.html">API</a></sub>

</div>

## Pages

| Page | Description |
|---|---|
| [Catgirl Quizzes](https://nyaaa.moe/quiz.html) | Personality scales, four-axis archetypes, memory puzzles, mini-quizzes |
| [How to Become a Nya](https://nyaaa.moe/guide.html) | Ten interactive steps with server-checked progress and a personal certificate |
| [Certificate Gallery](https://nyaaa.moe/nyashki.html) | Public paginated list of certificate holders stored in D1 |
| [Cat Weather](https://nyaaa.moe/weather.html) | Weather forecast in cat-speak |
| [Nya Translator](https://nyaaa.moe/translator.html) | Rephrases text across six cat voices via Groq |
| [Nya Metadata](https://nyaaa.moe/meta.html) | Shows what your browser exposes |
| [Nya API](https://nyaaa.moe/api.html) | JSON endpoints for meow counts and quotes |

## Stack

Plain HTML, CSS, and vanilla JavaScript served by Cloudflare Assets. A Cloudflare Worker handles `/api/*` with built-in rate limiters (`API_LIMIT` 60/min, `CERTIFICATE_LIMIT` 20/min, `TRANSLATE_LIMIT` 6/min), D1 stores guide progress and certificates, and Groq powers the translator using `GROQ_API_KEY`.

```mermaid
flowchart LR
    B["Browser<br/>HTML · CSS · Vanilla JS"]
    A["Cloudflare Assets<br/>dist/ static files"]
    W["Cloudflare Worker<br/>/api/* + Rate Limits"]
    D1[("Cloudflare D1<br/>progress & certificates")]
    G["Groq API<br/>cat-voice translator"]

    B <--> A
    B <-->|/api/*| W
    W <--> D1
    W -->|GROQ_API_KEY| G
```

## Local dev

```bash
npm ci
npx wrangler d1 migrations apply nyaaa-moe --local
npm run dev:cloudflare
```

Put `GROQ_API_KEY` into a local `.dev.vars` file (ignored by Git) to test the translator locally.

```bash
npm run build   # build dist/
npm run deploy  # deploy to Cloudflare
```

## Tests

```bash
npm test
```

Runs 15 tests via `node --test` and `jsdom` covering `/api/nya` bounds and rate limits, D1 session expiry, nickname validation, certificate issuance and pagination, admin moderation token, quiz flows, and same-origin translator checks.

## Docs

- [Cloudflare deployment, secrets, and D1](docs/DEPLOYMENT.md)
- [Certificates](CERTIFICATES.md)

---

By [Falkorq](https://github.com/Falkorq) · [falkorq.moe](https://falkorq.moe/)
