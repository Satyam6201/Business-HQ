# Slip Forwarder: handover notes

This was written for the developer taking over the bot. It describes what the code does as of 29 Dec 2026, how it's configured and deployed, and what to watch out for. For setup steps and a settings reference, see [README.md](README.md).

> **This repository is public.** The real group names, people's names, Telegram IDs, bot token and Claude API key are **not** in the repo, and must never be committed. They live in `config.json` on the PC (git-ignored) and/or in the host's environment variables (see [Configuration](#configuration)). Names like "Group A" and "Person B" in the docs and tests are placeholders.

## 1. What the bot does

It's a Telegram bot for bookkeeping. The bot is added to several Telegram groups where payments get reported (slip photos, PDF receipts, or text like "100000 USD sent to X"). For every payment it sees, it posts a short **text summary** into one recipient group, the "khata" (ledger) group:

```
💸 Payment slip
From: <payer>
To: <payee>
Amount: 40,000 USDT
```

The flow for each incoming Telegram update:

```
Telegram group message (photo / PDF / text)
   │  telegram.js: is the chat watched? (every group except recipient groups)
   ▼
Forwarder.receive()                      forwarder.js
   ├─ text with no digits or money words ─▶ ignored (never sent to Claude)
   ├─ duplicate file (sha256 seen before) ─▶ skipped, owner notified
   ├─ extract(): Claude reads the slip    extract.js
   │     ├─ not a payment ─▶ dropped (photos captioned "slip" are forced through)
   │     └─ { payer, payee, amount, currency, date, reference }
   ├─ findRule(): pick From/To from config.rules (by group and currency)
   ├─ approval needed? (global or per rule) ─▶ owner gets a ✅ Send / ✖️ Skip preview
   └─ deliver(): send the summary to every recipient, then a private report to the owner
```

### Captions: who counts as From and To

* **Default:** From is the **name of the group** the slip was posted in, and To is the **recipient's name** from config (e.g. "Khata").
* **Rules** override that for particular groups and currencies. The live setup (stored in the private config, not here) has three rules, in this shape:
  * Group A + USDT → From *Person A*, To *Person C via Person B*
  * Group A + USD → From *Person B*, To `{slip_payee}` (the receiver Claude read off the slip or message)
  * Group B + USDT → From *Person A*, To *Person D*
* `rules[].from` / `rules[].to` can use the placeholders `{slip_payee}` and `{slip_payer}`.
* The first matching rule wins. A rule's `currency` matches the currency Claude extracted, a whole word in the extracted amount, or a whole word in the sender's caption. So "USD" doesn't match "USDT".
* Group names are compared ignoring case, extra spaces and invisible emoji joiners (U+200D, U+FE0F). Group names made of emoji were the reason for this. A rule can also use a numeric `groupId`.

### Current live behaviour (the owner's choices)

* Recipients receive **text only**: `sendSlipFile: false`. The slip image isn't attached.
* **No approval step** for any rule. A USD rule used to require approval, and the owner asked for it to be removed.
* Slip reading with Claude is **on**.
* WhatsApp support was built first and later **removed completely** at the owner's request. The bot is Telegram only.

## 2. Code map

| File | Role |
|---|---|
| `src/index.js` | Entry point. Loads config from `CONFIG_JSON` env or `config.json`, validates it, sets up logging to `data/forwarder.log`, wires Telegram + extractor + forwarder. |
| `src/config.js` | `validateConfig()`. Fatal problems stop startup. "Setup" problems (no owner ID or recipients yet) only warn, so `/id` still works on a fresh bot. |
| `src/telegram.js` | grammY bot with long polling. Handles photos, documents, text, `/id` and `/start`, the Send/Skip callback buttons, and `my_chat_member` (tells the owner when the bot joins or leaves a group). Also provides the channel (sending) and the approver (owner previews and reports). |
| `src/forwarder.js` | Core logic: `receive` → `extract` → `findRule` → approve → `deliver`. Also `formatCaption`, `findRule`, `looksLikePaymentText`, dedupe. Pure enough to unit-test with fakes. |
| `src/extract.js` | One Claude Messages API call per slip, using `@anthropic-ai/sdk`. Sends the image, PDF or text plus a fixed prompt, and gets structured JSON back through `output_config.format` (`json_schema`). Model `claude-opus-5-5` by default (`readSlips.model` overrides it), `effort: low`, server-side refusal fallback (`server-side-fallback-2026-07-01`, `fallbacks: "default"`). API errors are turned into plain-English messages that get forwarded to the owner. |
| `src/store.js` | JSON file of sha256 → what was sent, used for duplicate detection. |
| `test/forwarder.test.js` | `node --test` unit tests with a fake channel and a fake extractor (no network). Run them with `npm test`. |
| `start.bat` | Windows double-click launcher: `npm install` on first run, then `npm start`. |

Dependencies: `grammy`, `@anthropic-ai/sdk`. Node 20 or newer, ESM.

## 3. Configuration

Settings come from **one** of these:

* **On a PC:** `slip-forwarder/config.json` (git-ignored; template in `config.example.json`).
* **On a cloud host:** environment variables:

| Variable | Contents |
|---|---|
| `CONFIG_JSON` | The whole config as one line of JSON, **without** secrets (ownerIds, recipients, rules, captionTemplate…). |
| `TELEGRAM_BOT_TOKEN` | Bot token from @BotFather. Overrides `telegram.botToken`. |
| `ANTHROPIC_API_KEY` | Claude API key. The SDK reads it automatically when `readSlips.apiKey` is empty. |
| `DATA_DIR` | Optional. Where `sent-slips.json` and `forwarder.log` go (default `./data`). |

Telegram prerequisites: in @BotFather, `/setprivacy` → **Disable**, otherwise the bot can't see group photos and text. If watching all groups is on but group messages are hidden, the bot logs a warning at startup. Get chat IDs by sending `/id` to the bot, or `/id` inside a group.

## 4. Where it runs (status needs checking)

* **Originally:** on the owner's Windows PC (`start.bat`, black console window). Only runs while that window is open.
* **Moving to Railway** (owner chose it on 17 Dec, starting on the free trial): Railway project *proud-consideration*, service *Business-HQ*, Root Directory `/slip-forwarder`, deploying from this repo's default branch. `CONFIG_JSON` was set. **The last confirmed state** was that `TELEGRAM_BOT_TOKEN` and `ANTHROPIC_API_KEY` still had to be added by the owner, followed by a deploy. **Whether it went live hasn't been confirmed.** Check the Railway dashboard: the service should show *Online*, with "Telegram bot @… is running" in the deploy logs.
* There are also two unused Railway projects (*vigilant-expression*, *adequate-bravery*) left over from earlier attempts. They can be deleted.
* Railway's repo connection was made while the repo belonged to `msinghmarvels`. After the transfer to `Satyam6201`, check that auto-deploys still trigger, and reconnect the GitHub source if not.

## 5. Gotchas and known limitations

* **Only one instance may poll.** Telegram long polling allows a single `getUpdates` consumer. If the PC copy and the Railway copy run together, one gets a 409 Conflict. Make sure the PC copy is stopped.
* **Dedupe is lost on redeploys** on Railway unless you attach a volume and point `DATA_DIR` at it. The worst case is a re-posted old slip being forwarded again.
* **Approval state is in memory.** A restart forgets pending Send/Skip previews, and the bot then says the slip is "no longer pending".
* **Cost:** one Claude call per photo or PDF, and per text message that passes the money-word pre-filter (`looksLikePaymentText`). At `effort: low` that's well under a cent each.
* **Failures are surfaced, not silent.** If Claude can't read a photo, it's still forwarded with "not read" fields. A text message that can't be checked is dropped, and the owner gets a ⚠️ message (at most one every 10 minutes).
* **Default branch name.** The repo was empty when this was built, so the working branch `claude/project-thread-fqf9r7` became the default branch. You may want to rename it to `main`. Update Railway's branch setting if you do.
* **Leftovers on the owner's PC** (`C:\Users\HP\tv folder\Business HQ\slip-forwarder\`): an unused `src/whatsapp.js` and `data/whatsapp-auth/` from the WhatsApp era, plus `railway-CONFIG_JSON.txt` (the non-secret config used for Railway). The PC's `config.json` holds the real token and key.

## 6. Ideas not built yet

* Persist dedupe and approval state (Railway volume or a small database).
* Switch from long polling to a webhook if it ever moves to serverless.
* Rename the default branch to `main`.
