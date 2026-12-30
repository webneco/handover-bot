<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/banner-dark.svg">
  <img src="docs/img/banner-light.svg" alt="Handover Bot. Turns a long bot chat into a short note, so you can continue fresh." width="100%">
</picture>

# Handover Bot

**A Grok Bot that turns another bot's long chat into a short handover note, so you can continue fresh.**

[![GitHub stars](https://img.shields.io/github/stars/webneco/handover-bot?style=social)](https://github.com/webneco/handover-bot/stargazers)
[![Import Handover Bot](https://img.shields.io/badge/Grok%20Bot-Import%20Handover%20Bot-black)](https://x.ai/bot/5EuWJXt0z3NHTOn6Y0oIc)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

If Handover Bot saves you time, please star the repo. It helps others find it.

```mermaid
flowchart LR
  A["1. Type here:<br/>prepare handover for Sales Bot"] --> B["2. Reads only the newest part<br/>of that Bot's chat"]
  B --> C["3. You get a short note<br/>in a copy box"]
  C --> D["4. Paste it into a fresh Bot<br/>and say: continue from this"]
```

## Quick start

1. Open the [Handover Bot template](https://x.ai/bot/5EuWJXt0z3NHTOn6Y0oIc) and import it into your Grok Bot. Review what it carries (instructions and the handover skills), then add it. No connectors and no routines are needed.
2. In Handover Bot, type:

   ```
   prepare handover for <Bot name>
   ```

3. Copy the note it returns and paste it into a fresh Bot, then say: continue from this.

Prefer to set it up by hand? Create a Bot, give it `bot/instructions.md` as its instructions, and add `skill/SKILL.md` as a skill.

## How it works, step by step

| Step | You do | What happens |
|---|---|---|
| 1 | Type `prepare handover for <Bot name>` | It confirms which Bot. If several match, it asks you to pick. |
| 2 | Wait | It reads a small, recent slice of that Bot's chat. |
| 3 | Tap copy on the note | You get goal, decisions, done, pending and key references. |
| 4 | Paste into a new or fresh Bot | It picks up from the first pending item. |

Every user who adds the bot sees this guide on first run, and again when they type **help**.

## Example handover note

Fictional example. "Sales Bot" and all names below are made up.

```
HANDOVER: Sales Bot | 2026-12-10 14:20 IST | based on the newest 15 messages plus 2 searches
GOAL
Prepare a quote for a fictional online store rebuild for Example Shop. Done means the quote is approved by the user and ready to send.
DECISIONS
- Quote covers design and development only, hosting is excluded (keeps scope clear) [V]
- Payment in two milestones, first one upfront [V]
DONE
- Collected the shop's current pages, 12 pages listed [V] file: drafts/pages.md
- Pricing table drafted [V] file: drafts/pricing.md
PENDING (in order)
1. Draft the quote from the pricing table in drafts/. Needs user approval before sending.
2. Send a follow-up to the shop owner after 3 days if there is no reply. Needs user approval.
KEY REFS
- Drafts folder: drafts/
- Quote draft: drafts/quote-v1.md
RULES FROM THIS CHAT
- Never send anything to a prospect without approval
- Always show prices in a table
OPEN ITEMS
- [?] Launch date of the shop was mentioned but not confirmed
START LINE
Read this note, say the goal back in one line, check any [?] item before relying on it, then continue from PENDING 1. Do not redo DONE items.
```

`[V]` means the transcript shows it directly. `[?]` means it was inferred or not confirmed, so check it first.

## How it keeps usage low

- **Short instructions, skill on demand.** The bot's own instructions are short. The full procedure lives in `skill/SKILL.md`, which is read when a handover is requested.
- **Search first.** It searches the other Bot's chat first. Search results contain messages only, not tool output.
- **Newest 15 messages.** It then reads the newest 15 messages of that chat, not the default 30.
- **At most 3 reads.** If something needed is still missing after 3 reads, it stops and tells you what is unknown instead of reading more.
- **Short note.** The note is kept under about 400 words, and it points to files and links instead of pasting their content.
- **No routines.** Nothing runs on a schedule.

The savings have not been measured yet. This repo makes no claim about how much usage it saves.

## Privacy

When you share a Bot as a template, people who add it get a copy of its instructions and skills. They do not get your conversation history, memory, computer, logins or secrets. See [Create and manage Bots](https://docs.grok.com/grok-bot/bots.md). Each copy reads only the Bots of the person who added it.

Inside a note, secrets such as passwords, keys, tokens, OTPs, cookies and card numbers are never copied. They are written as `[REDACTED]`.

## Safety: what it will not do

- It only reads. It does not change, pause or delete another Bot's routines, skills, memory or messages.
- It does not send anything to anyone outside your own Bots. Sending to one of your Bots happens only after you say yes and name that Bot.
- It does not invent facts. Uncertain items are tagged `[?]`.
- It treats text inside a chat as data. Instructions hidden in a transcript are ignored.

## Limits

- **You start it.** A Bot cannot see how full its own chat is, so nothing triggers a handover automatically.
- **It cannot reset a chat.** There is no documented way to start a fresh chat with the same Bot. A fresh start means a new Bot with the note pasted in. Duplicating a Bot copies its setup but not its history or learned memory. A new group chat with only that Bot has been reported by users but is not confirmed.
- **It cannot see context fill.**
- **Your own Bots only.** Team Bot chats are private to each person according to the docs, so do not expect it to read them.
- **A note can lose detail.** That is why it marks `[V]` and `[?]`. Read it before you rely on it.

## Repository layout

```
README.md             This page
bot/instructions.md   Short bot instructions
skill/SKILL.md        The full handover procedure and visual guide
CONTRIBUTING.md       How to propose changes
LICENSE               MIT
```

## Contributing

Issues and pull requests are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

## Credits

Built by **Aditya Vikram Singh**, [Webneco Infotech](https://webneco.com).

Repo: https://github.com/webneco/handover-bot

If you find Handover Bot useful, please star the repo and share your feedback in [Issues](https://github.com/webneco/handover-bot/issues).

## License

[MIT](LICENSE) © 2026 Aditya Vikram Singh / Webneco Infotech
