# Free AI Credits — a verified dataset of free AI tokens, credits and API tiers

A machine-readable dataset of **free AI credits, token allowances, API trials and cloud credits** that developers can actually claim. Every entry is checked against the vendor's official pricing or docs page and carries a `verifiedAt` date.

Companion data for **[AiRoads.net](https://airoads.net)** — a searchable AI tools directory and free-compute board in 10 languages.

## What is inside

| File | Rows | Language |
| --- | --- | --- |
| `data/free-offers.json` | 93 | English |
| `data/free-offers.zh-Hans.json` | 93 | 简体中文 |

Each record:

```json
{
  "id": "codex-students",
  "provider": "OpenAI",
  "product": "Codex for Students",
  "owner": "OpenAI",
  "type": "signup-credit",
  "badge": "Student credit",
  "summary": "$100 in ChatGPT credits for verified university students in the US and Canada",
  "detail": "…",
  "risk": "US and Canada students only; student verification required",
  "officialUrl": "https://developers.openai.com/community/students",
  "verifiedAt": "2026-12-29",
  "gated": true,
  "tags": ["New user"],
  "logo": "/logos2/OpenAI_Codex.png",
  "creditUsd": 100
}
```

### Field notes

- `type`: `daily-token` · `daily-credits` · `monthly-credits` · `signup-credit` · `api-trial` · `free-chat`
- `creditUsd`: headline value in USD when the vendor publishes one (otherwise omitted)
- `risk`: human-readable caveats (card required, region, expiry, verification)
- `verifiedAt`: date the offer was last checked against the vendor page

## Who this is for

- Developers picking a free LLM / image / voice API tier
- Writers comparing free AI plans (daily vs monthly vs one-time)
- Anyone building a "free AI tools" list or bot on top of structured data

## Quick usage

```js
import fs from 'node:fs'
const offers = JSON.parse(fs.readFileSync('data/free-offers.json', 'utf8'))

// free model APIs that do not require a card
const noCard = offers.filter((o) => o.tags?.includes('No card') && o.type !== 'free-chat')
console.log(noCard.length, 'no-card offers')
```

## Updates

The dataset is refreshed as vendor terms change — free tiers move roughly every quarter. `verifiedAt` is the authoritative date per row. The full, filterable board lives at **[airoads.net/free-compute](https://airoads.net/en/free-compute/)** (10 locales).

## Contributing

Spotted a changed quota or a dead offer? Open an issue with the provider name, the new terms and a link to the official page. Pull requests that correct data are welcome.

## License

Data and text are released under **[CC0 1.0](LICENSE)** — use them in anything, with or without attribution.
