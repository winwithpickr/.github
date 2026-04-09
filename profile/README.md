# Pickr

**Verifiable giveaway picker for X and Telegram.** Hosts tag `@winwithpickr` on X
or run `/pick` on Telegram, and the bot fetches entries, applies conditions,
picks verifiably-random winners with a Solana-anchored seed, and replies inline —
no external links, no app install, no sign-up for participants.

Live at **[winwithpickr.com](https://winwithpickr.com)**.

---

## The SDK ecosystem

Pickr is split into a set of small, focused SDKs plus a private server that
wires them together to run the live service. The SDKs are open source (MIT)
and usable independently — you can build your own giveaway bot on top of them
without touching the hosted service.

```
                          ┌──────────────────┐
                          │   pickr-engine   │
                          │ (platform core)  │
                          └────────┬─────────┘
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
        ▼                          ▼                          ▼
┌───────────────┐        ┌───────────────────┐      ┌──────────────────┐
│ pickr-twitter │        │  pickr-telegram   │      │ pickr-anthropic  │
│   (X SDK)     │        │  (Telegram SDK)   │      │  (Claude SDK)    │
└───────┬───────┘        └─────────┬─────────┘      └─────────┬────────┘
        │                          │                          │
        └──────────────────────────┼──────────────────────────┘
                                   │
                                   ▼
                          ┌──────────────────┐
                          │      pickr       │
                          │ (private server) │
                          └──────────────────┘
```

### Repos

| Repo | What it is |
|------|------------|
| **[pickr-engine](https://github.com/winwithpickr/pickr-engine)** | Platform-agnostic core — seeded PRNG, pool pipelines, shared models, post-pick plugin contract |
| **[pickr-twitter](https://github.com/winwithpickr/pickr-twitter)** | X/Twitter SDK — OAuth 1.0a signing, mention polling, reply formatting, natural-language command parsing |
| **[pickr-telegram](https://github.com/winwithpickr/pickr-telegram)** | Telegram SDK — Bot API wrapper, Mini App HMAC auth, entry flows, HTML reply rendering |
| **[pickr-anthropic](https://github.com/winwithpickr/pickr-anthropic)** | Claude integration — natural-language command extraction, deadline extraction with ESPN sport context, LLM-scored predictions |
| **pickr** | Private Ktor server on Railway that orchestrates the SDKs — hosts the live `@winwithpickr` bot |

---

## Why Pickr

- **Verifiable** — every result is reproducible from a public seed hash. Anyone
  can independently re-run the pick and verify the outcome.
- **Inline** — the entire flow happens inside the conversation. No external
  links for participants, no app install, no wallet.
- **Predictions** — beyond random picks, Pickr runs LLM-scored prediction
  contests: semantic matching, ESPN-backed deadlines, and an early-pick bonus
  that rewards conviction on sports and market questions.
- **Composable** — the SDKs are small, typed, and independent. Build your own
  giveaway tool on `pickr-engine` + `pickr-twitter` without running the server.
