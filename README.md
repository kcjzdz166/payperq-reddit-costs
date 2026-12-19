# PayPerQ Reddit: What Users Actually Say, Is It Legit, and What It Really Costs (No Subscription, $0.10 Top-Ups, 5.5% Markup)

Search "payperq reddit" and you won't find much, because there isn't much to find. Reddit discussion of PayPerQ (PPQ.AI), the pay-per-prompt AI chat app and API gateway, consists almost entirely of two posts written by the founder himself plus a handful of user comments underneath. There are no independent Reddit reviews, no complaint threads, no "I got scammed" stories either.

The short verdict from checking the product directly in December 2026: PayPerQ looks legitimate. Its markup is verifiable and comes out to about 5.5% over upstream prices, top-ups start at $0.10 with no account required, and its privacy claims are partially backed by open-source code you can check yourself. It also has clearly documented limits, which I'll get into, because they matter more here than on a typical AI subscription.

> **Who this is for:** people who don't want a $20/month subscription, want to pay in Bitcoin Lightning or Monero without signing up, or want to try models from several companies without locking into one ecosystem. There's a genuinely free model, and the average chat user spends about $4 a month. Prices are per message, so a cheap model costs fractions of a cent per query.
>
> 👉 [Open PayPerQ's chat, pick a model, and top up from $0.10](https://ppq.ai/invite/febae3ed)

## What Reddit actually says about PayPerQ

Both substantial Reddit threads were started by Matt Ahlborg, the founder (a Bitcoiner since 2013, by his own description). The first, on r/litecoin in September 2024, announced Litecoin top-ups. The second, on r/Bitcoin in January 2025, laid out the full feature set and use cases. Keep in mind these are self-promotional posts; on the r/litecoin thread, a moderator actually asked him to declare his affiliation after the initial post went up without disclosure.

The user comments are few, but they're the most useful part:

- On the r/litecoin thread, one user wrote that they initially suspected a scam "since it looks too good: no sign-up, no KYC, paying with crypto," paid anyway, and it worked. They specifically praised the credit_id account system, saying it's rare for a site to respect privacy that way. The founder responded by confirming there's also a referral link system, which is worth knowing when you evaluate glowing mentions.
- On r/Bitcoin, a user asked whether it works over Tor. It does, and the founder added that a bookmark feature exists because privacy browsers routinely delete the credit ID stored locally.
- Another user asked the blunt question: "Why is this idea so great, yet it hasn't gained much attention? How many users?" The founder's answer: Reddit moderators approved the post late at night so it got no traction, the user base is "respectable and growing" but not on Reddit, and he declined to share numbers. He also mentioned the company had been running for nearly a year with two full-time employees (as of January 2025).
- One user reported that Sonnet queries worked fine but a DeepSeek R1 request hung without answering. The founder attributed it to extremely high DeepSeek demand at the time. That was January 2025, so treat it as a dated snapshot, not a current status report.

In that same thread, the founder positioned the service against OpenRouter: PayPerQ charges a margin on provider costs and isn't much different in price, but OpenRouter skews toward B2B and technical users who plug API keys into tools like OpenWebUI. Whether you agree with his claim that PayPerQ's UI is more advanced is a matter of taste; the pricing difference, as you'll see below, is basically nil.

## What it costs: no plans, just pay per message

PayPerQ has no subscription tiers at all, so there's no plan table to compare. The pricing structure fits in a few rows:

| How it works | Cost | Notes |
| --- | --- | --- |
| Free Model | $0 | Pick "Free Model" in the model menu; no balance needed |
| Pay per message | Each model's own token price, plus about 5.5% | Input includes your message and conversation history; output is the reply |
| Minimum top-up | $0.10 | Lightning, on-chain Bitcoin, Litecoin, Liquid, Monero, or card |
| Subscription | None | No monthly fee, no tiers to choose between |

One detail that catches people: because input includes conversation history, longer chats cost more per message than the first one did. Token context is billed, not just your new text.

The 5.5% markup is the part worth verifying, and it checks out exactly. Venice-named models cost 1.055 times Venice's own listed prices (for example, Venice: Uncensored is $0.211 per million input tokens against Venice's $0.20), and models like Hermes 4 405B cost 1.055 times OpenRouter's listed prices. For comparison, OpenRouter charges no inference markup but takes a 5% to 5.5% fee when you buy credits. In practice you pay about the same at either one. The real difference is payment method and whether an account is required.

If you're using mainstream models, current examples from the pricing page (fetched December 13, 2026): Claude Sonnet 5.5 runs $2.11 input / $10.55 output per million tokens, Claude Haiku 5.5 runs $0.1055 / $0.5275, and DeepSeek V3.1 runs $0.26375 / $1.00225. The catalog currently lists 359 text models plus image, video, and audio options; a third-party review counted 382 models total in October 2026.

Since "uncensored" comes up in most PayPerQ discussions, here are the 7 uncensored models it resells, with the cost of a typical short chat (1,000 tokens in, 500 out):

| Model | Input / $1M tokens | Output / $1M tokens | Context | ~Cost per 1,000 short chats |
| --- | --- | --- | --- | --- |
| GLM 4.7 Flash Heretic | $0.0739 | $0.422 | 200K | ~$0.28 |
| Venice: Uncensored | $0.211 | $0.9495 | 128K | ~$0.69 |
| Venice Role Play Uncensored | $0.5275 | $2.11 | — | — |
| Gemma 4 Uncensored | $0.1714 | $0.5275 | 256K | — |
| Cydonia 24B V4.1 | $0.3165 | $0.5275 | — | — |
| Hermes 4 405B | $1.055 | $3.165 | — | ~$2.64 |
| Magnum v4 72B | $2.6375 | $5.275 | — | — |

GLM 4.7 Flash Heretic is the cheapest and the only abliterated model; Magnum v4 72B is the most expensive. One honest note: PayPerQ doesn't market itself as an uncensored provider. It simply resells Venice's models (served directly from Venice) and these fine-tunes alongside everything else.

Prices move as upstream providers change theirs, so treat the checkout page as the final word.

👉 [See PayPerQ's current model prices and pick one](https://ppq.ai/invite/febae3ed)

## Privacy: what's actually verified, and where it stops

This is where PayPerQ differs most from the average "we care about privacy" AI site, and also where the fine print matters.

The verifiable part: text chats from both the web app and the API are decrypted only inside an AWS Nitro Enclave, an isolated machine that neither PayPerQ staff nor AWS can log into. The TLS connection from your device terminates inside the enclave. The enclave code is open source and reproducibly built, and before sending anything, the web app fetches the enclave's AWS-signed attestation and compares its code fingerprint against the published build. If verification fails, the app refuses to send. You can verify requests from your own machine with `npx ppq-private-mode`. That's a stronger position than a policy promise, and it's rare in this market.

Now the limits, which the site itself documents:

1. **On most models, the AI provider still reads your prompt**, because that's where the model runs. It arrives without your identity attached, but it arrives in readable form. E2EE models are the exception: they run on confidential-computing GPUs, so even the provider can't read them. None of the uncensored models listed above are E2EE.
2. **Images, video, and audio don't go through the enclave yet.** Text only.
3. **Your IP address is visible at the network edge and stored with your request records.** PayPerQ sees your credit ID, model, token counts, and timestamps; it says it doesn't store prompt text.

A third-party privacy rubric scored PayPerQ 45/100 (joint 10th of 35 providers) in October 2026. It earned full marks for no signup, crypto payments, disclosing upstream hosts, and the open-source enclave. It lost points for two things: the privacy policy says nothing about whether prompts can be used for training, and there's no named legal entity or jurisdiction anywhere. If either of those matters to you, factor it in.

Data storage is tiered. With no account, chat history lives only in your browser; clear it and it's gone. With a passkey, your browser encrypts history with AES-256-GCM before syncing, so the server holds only ciphertext. With email, Google, or GitHub login, a synced copy sits on PayPerQ's servers without end-to-end encryption. Through the API, no conversation content is retained, but zero data retention is opt-in per request, so you have to set it yourself on every API call.

One more thing about the credit ID: it works like cash. Whoever holds it can spend the balance, and PayPerQ cannot recover it for you. If you pay by card, the card gets tied to your credit ID on PayPerQ's side (though never passed to model providers). If that bothers you, pay with Bitcoin, Lightning, or Monero.

## Using it with Claude Code, Cursor, and other tools

The API is OpenAI-compatible at `https://api.ppq.ai/v1`, so the OpenAI SDKs and most tools work unchanged; Cursor, Cline, and Jan are confirmed to work. Claude Code runs on the native Anthropic endpoint by setting `ANTHROPIC_BASE_URL=https://api.ppq.ai`. PayPerQ imposes no account-level rate limits, but individual models can still return HTTP 429 when the upstream provider is saturated, which is exactly what happened with DeepSeek in that Reddit thread. Per-message billing means an agent session costs what it actually uses, not a flat monthly fee.

👉 [Get an API key and pay only for what your agents use](https://ppq.ai/invite/febae3ed)

## Who PayPerQ is right for, and who should look elsewhere

|  | Uncensored models | Pricing | Account needed | Privacy score (third-party) |
| --- | --- | --- | --- | --- |
| PayPerQ | 7 | ~5.5% over upstream | No | 45/100 |
| Venice | Sells its own | ~5% cheaper than PPQ | Yes | 55/100 |
| OpenRouter | 18 | No markup, 5–5.5% credit fee | Yes (names its New York jurisdiction) | 65/100 |
| NanoGPT | — | Crypto from $0.10 | No | 35/100 |

A few decision rules based on those verified numbers:

- **You want "the provider can't see my prompt" and no account:** use PayPerQ's E2EE models, or accept the tradeoff with everything else. Venice itself is about 5% cheaper for its own models, but requires registration.
- **You care most about complete privacy documentation:** OpenRouter discloses more basics (jurisdiction, training posture) and scores 65/100, for roughly the same effective cost. It needs an account.
- **You want the biggest no-signup catalog:** NanoGPT lists 137 models with crypto from $0.10, though it scored lower on privacy at 35/100.
- **You just want to dabble without commitment:** PayPerQ's free model plus a $0.10 top-up is the lowest-risk entry point of the bunch.

Before you top up, three things to confirm: back up your credit ID somewhere safe, because a lost balance is gone for good; set zero data retention per request if you're calling the API; and check whether the model you want is labeled E2EE if provider visibility is a dealbreaker for you. The average user pays about $4 a month and ~$0.02 per query, so a $0.10 first top-up will tell you everything you need to know before you commit more.

👉 [Top up $0.10 and try a free model before committing anything](https://ppq.ai/invite/febae3ed)
