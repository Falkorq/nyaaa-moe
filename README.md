<div align="center">

<p>
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

<h1>nyaaa.moe</h1>

**La Soleil night cafe — catgirl quizzes, mini-tools, and Cloudflare Workers.**

Static vanilla JavaScript frontend served via Cloudflare Assets, backed by a
Cloudflare Worker API (`/api/*`), D1 SQLite database for progress & issued
certificates, rate-limited endpoints, and a Groq-powered cat-voice translator.

[![Live](https://img.shields.io/badge/live-nyaaa.moe-C25E83?style=flat-square)](https://nyaaa.moe/)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare-Workers%20%2B%20D1-F38020?style=flat-square&logo=cloudflare&logoColor=white)](wrangler.jsonc)
[![Stack](https://img.shields.io/badge/stack-Vanilla_JS%20·%20Groq-2CA5E0?style=flat-square)](#architecture)
[![Tests](https://img.shields.io/badge/tests-15_passed-2ea44f?style=flat-square)](#tests)

<a href="https://nyaaa.moe/">
  <img src="docs/cover.svg" alt="nyaaa.moe — La Soleil night cafe cover" width="820" />
</a>

<sub><a href="https://nyaaa.moe/"><b>Enter the cafe</b></a> · <a href="https://nyaaa.moe/quiz.html">Take a quiz</a> · <a href="https://nyaaa.moe/api.html">Explore API</a></sub>

</div>

> [!NOTE]
> `nyaaa.moe` runs entirely on Cloudflare's edge stack (`Assets` + `Workers` +
> `D1` + built-in `ratelimits`) with zero frontend frameworks. Secrets stay in
> Wrangler secrets (`GROQ_API_KEY`) and local `.dev.vars`.

## Contents

- [Tonight's menu](#tonights-menu)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Tests](#tests)
- [Project layout](#project-layout)
- [Docs](#docs)

## Tonight's menu

| Page | What it offers |
|---|---|
| [Catgirl Quizzes](https://nyaaa.moe/quiz.html) | Personality scales, four-axis archetypes, memory & IQ puzzles, and mini-quizzes |
| [How to Become a Nya](https://nyaaa.moe/guide.html) | Ten interactive steps with server-verified progress and a personal certificate |
| [Certificate Gallery](https://nyaaa.moe/nyashki.html) | Paginated public wall of certificate holders stored in D1 |
| [Cat Weather](https://nyaaa.moe/weather.html) | Weather forecast translated into cat-speak |
| [Nya Translator](https://nyaaa.moe/translator.html) | One phrase rephrased across six cat voices via Groq |
| [Nya Metadata](https://nyaaa.moe/meta.html) | Inspector showing what your browser reveals |
| [Nya API](https://nyaaa.moe/api.html) | Public JSON endpoints for meow counts and quotes |

## Architecture

```mermaid
flowchart LR
    B["Browser<br/>Vanilla HTML · CSS · JS"]
    A["Cloudflare Assets<br/>dist/ static bundle"]
    W["Cloudflare Worker<br/>/api/* + Rate Limits"]
    D1[("Cloudflare D1<br/>progress & certificates")]
    G["Groq API<br/>cat-voice translator"]

    B <--> A
    B <-->|/api/*| W
    W <--> D1
    W -->|server secret| G
```

Three built-in Cloudflare Worker rate limiters protect `/api/*`:
- `API_LIMIT`: 60 requests / 60s
- `CERTIFICATE_LIMIT`: 20 requests / 60s
- `TRANSLATE_LIMIT`: 6 requests / 60s (same-origin checked, single server model)

## Quick start

Requires Node.js and npm:

```bash
npm ci
npx wrangler d1 migrations apply nyaaa-moe --local
npm run dev:cloudflare
```

Open the local URL printed by Wrangler. To test the Groq translator locally, add
`GROQ_API_KEY` to `.dev.vars` (ignored by Git).

Build static assets into `dist/` or deploy to Cloudflare:

```bash
npm run build
npm run deploy
```

## Tests

```bash
npm test
```

Runs **15 automated tests** via `node --test` and `jsdom` covering `/api/nya`
bounds & rate limiting, D1 session expiry, nickname validation, certificate
issuance & gallery pagination, admin-token moderation, quiz hub & memory puzzle
flows, and same-origin translator enforcement.

## Project layout

```text
index.html · quiz.html · guide.html    # Multi-page vanilla HTML/CSS/JS frontend
nyashki.html · weather.html · api.html # Gallery, weather, metadata & API explorer
translator.html · certificate.html     # Groq translator & shareable certificates
worker/                                # Cloudflare Worker router & D1 handlers
migrations/                            # D1 SQLite schema migrations
test/                                  # Node test runner + jsdom integration suite
build.mjs · dev.mjs · wrangler.jsonc   # Build script, local dev server & Worker config
netlify/                               # Legacy serverless functions kept for rollback
docs/                                  # Cover artwork & Cloudflare deployment guide
```

## Docs

- [Cloudflare deployment, secrets & D1](docs/DEPLOYMENT.md)
- [Certificates specification](CERTIFICATES.md)

---

Built by [Falkorq](https://github.com/Falkorq) · Personal site: [falkorq.moe](https://falkorq.moe/)
