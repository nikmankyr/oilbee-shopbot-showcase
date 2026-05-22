# Oil&Bee ShopBot

**Embeddable bilingual AI shop assistant.**
A drop-in chat widget that acts as a knowledgeable, persuasive sales assistant for an e-commerce store — bilingual Greek/English, aware of the full product catalog, and able to make personalised recommendations.

🌐 **Live:** [shopbot.replyo.gr](https://shopbot.replyo.gr)
🛍️ **Used by:** [Oil&Bee](https://oilandbee.com), a natural cosmetics brand in Kavala, Greece

> Source is in a private repository. This page is a public overview. Reach out at [nikmankyr@gmail.com](mailto:nikmankyr@gmail.com) for a code walkthrough.

---

## The problem

Small e-commerce stores don't have the budget for live chat staff but lose conversions when customers have a single question and no way to ask. Generic chatbots either don't know the catalog or sound like form-filling robots — neither closes a sale.

## The solution

A chat widget that *actually* knows the products — every ingredient, every age group, every recommended pairing. Talks Greek with Greek customers, English with everyone else, auto-detected from the first message. Sounds like a warm shop assistant, not a help-desk script.

## Features

- **Bilingual auto-detect** — Greek/English from the first message, sticks with that language
- **Full catalog awareness** — 122+ products with prices, ingredients, benefits, age-group routing
- **Two-level category navigation** — ΠΡΟΣΩΠΟ → eye cream, day cream, night cream, etc.
- **Product pairings** — recommends complementary products (Mastic Radiance day cream + Skin Repair night cream)
- **Soap categorisation** — routes by intended use (face, body, hair)
- **Google review nudge** — prompts satisfied customers to leave a review after a positive interaction
- **Admin analytics dashboard** — sessions, messages, top questions
- **Persistent analytics** — MongoDB Atlas, survives restarts
- **Embeddable** — single `<script>` tag, no framework, no bundler

## Embed it

```html
<script src="https://shopbot.replyo.gr/widget.js" defer></script>
```

That's the whole integration.

## Architecture

```
┌────────────────────────┐      ┌─────────────────┐
│ widget.js (any site)   │─────▶│ Express server  │
│ - chat bubble UI       │      │ + Claude SDK    │
│ - session ID           │      │ + catalog kb    │
│ - language detection   │      │ + rate limits   │
└────────────────────────┘      └────────┬────────┘
                                         │
                              ┌──────────┴──────────┐
                              ▼                     ▼
                       ┌──────────────┐    ┌────────────────┐
                       │ Claude API   │    │ MongoDB Atlas  │
                       │ (Anthropic)  │    │ (analytics)    │
                       └──────────────┘    └────────────────┘
```

## Tech stack

| Layer | Tech |
|-------|------|
| Frontend widget | Vanilla JS (no framework, no build step) |
| Backend | Node.js, Express |
| AI | Anthropic Claude SDK |
| Database | MongoDB Atlas (analytics) |
| Hosting | PM2 on Netcup VPS, Let's Encrypt |

## Engineering notes

- **Language stickiness** — early version language-detected on every message, which caused mid-conversation flips ("ναι, do you have it in 50ml?" tripped the detector to English). Now language is decided on the first message and locked for the session.
- **Catalog as system prompt** — the 122-product catalog fits inside Claude's context comfortably, so it lives in the system prompt rather than RAG. Simpler, no embeddings infra to maintain, and the model can reason across the full catalog (pairings, alternatives) instead of just retrieving the nearest match.
- **Prompt injection defense** — sanitizer strips known injection patterns (instructions to ignore the persona, role-reset attempts) before the message hits the model.
- **Analytics-first design** — MongoDB writes are async/fire-and-forget; the chat path doesn't block on logging. If Mongo is down the bot still talks.

## Persona design

The bot presents as a warm, knowledgeable shop assistant — not a generic chatbot. Recommends with confidence, knows the story behind each product, handles casual browsers and ready-to-buy customers differently. The persona was tuned through ~30 iterations of real conversation logs.

## Status

Live in production. Pattern is reusable — same engine ships behind Replyo's widget for vacation rentals.

---

*Built by [@nikmankyr](https://github.com/nikmankyr). For more projects see [my profile](https://github.com/nikmankyr).*
