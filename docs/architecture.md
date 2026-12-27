# Architecture

How the COR Church Camp 2027 website and its camp chat fit together.

```
 DEPLOY         git push to main                       npm run deploy (Wrangler)
                       │                                            │
                       ▼                                            ▼
┌─ GITHUB PAGES ──────────────────────┐      ┌─ CLOUDFLARE WORKER "cor-camp-chat" ─┐
│ en/, zh/       short language links │      │ POST /chat                          │
│    └─▶ index.html  the whole site   │      │  1. origin allowed?                 │
│ assets/        photos, QR, .ics     │ fact │  2. rate limit (20/min per IP)      │
│ camp-facts.md  chat's only source ──┼─────▶│  3. question ≤ 300 chars            │
│                                     │sheet │  4. Turnstile token valid?          │
│                                     │      │  5. load facts (cached 5 min)       │
│                                     │      │  6. rules + facts + question → AI   │
└──────────────────┬──────────────────┘      └───┬─────────────┬──────────────┬────┘
                   │ page + assets               │ ▲           │ ▲            │ ▲
                   ▼                             │ │           │ │            │ │
┌─ VISITOR'S BROWSER ─────────────────┐   answer │ │   verify  │ │     prompt │ │
│ index.html (HTML + CSS + JS)        │          │ │   token   │ │ ok         │ │ reply
│  ├ EN / ZH switch (ZH table)        │          │ │           ▼ │            ▼ │
│  ├ quick answers (no network)       │◀─────────┘ │     ┌───────┴─────┐ ┌──────┴──────┐
│  └ typed chat ──────────────────────┼────────────┘     │ TURNSTILE   │ │ WORKERS AI  │
│      question + token + last 2 Q&As │                  │ robot check │ │ GLM 4.7     │
│                                     │   get token      │             │ │ Flash       │
│  Turnstile widget ◀─────────────────┼─────────────────▶│             │ │             │
└──────────────────┬──────────────────┘                  └─────────────┘ └─────────────┘
                   │ plain links
                   ▼
   Google Maps · Apple Maps · Waze · Google Calendar · cor.org.sg
```

## Parts

- **Static site:** [`index.html`](../index.html) is the whole site in English and Simplified Chinese, with no build step. `en/` and `zh/` are short links that open it in one language.
- **Camp chat:** [`chat-worker/src/index.js`](../chat-worker/src/index.js) is the only server code. It answers from [`camp-facts.md`](../camp-facts.md) only. There is no database, and questions and answers are not saved.

## Deploying

| Change | How it goes live |
|---|---|
| Website or `camp-facts.md` | Push to `main`. GitHub Pages republishes, and the chat picks up new facts without a redeploy. |
| Worker code or `wrangler.jsonc` | Run `npm run deploy` in `chat-worker/`. |

For the step-by-step journey of one chat question and the setup steps, see [chat-worker/README.md](../chat-worker/README.md).
