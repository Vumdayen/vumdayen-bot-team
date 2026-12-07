# Vumdayen bot team

How Steve, founder of Vumdayen, runs a team of Grok Bots as a small business: who does what, what the rules are, what has shipped, and the Windows app the team is building for itself.

This repository is a showcase. It holds a README and two sample screenshots. There is no application code here.

Vumdayen is the company. Steve is the founder.

- Site: [vumdayen.com](https://vumdayen.com)
- X: [@Vumdayen](https://x.com/Vumdayen)
- Guides: [vumdayen.com/guides](https://vumdayen.com/guides)

> Independent project. Not affiliated with or endorsed by xAI or the makers of the tools mentioned here.

## 1. The team

The team is 15 Grok Bots, counted from the live team map. This README describes 13 of them. The other two are not covered in this showcase.

One bot leads. Every other bot has one job.

| Bot | Job in one line |
| --- | --- |
| Yasmin | Team lead. Routes the work, runs the quality check, sends the 8 AM update. |
| The Strategist | Business strategy. Plans business work and keeps parked ideas. |
| The Clerk | Paperwork. Researches and drafts business paperwork and agreements for Steve's yes. |
| The Treasurer | Money watch. Watches money and budgets and logs guide sales. |
| The Trader | Day-trading strategy research. |
| The Author | Writes and lists the bot guides. |
| The Voice | Runs the X and TikTok posts. Replies and DMs stay drafts. |
| The Architect | Owns the websites, and builds the Bot Office Windows alpha. |
| The Engineer | Designs bots, audits routines, reviews code and security. |
| The Quartermaster | Usage tracking. The only bot that reads the weekly usage figure. |
| The Watchtower | Site-down alerts, urgent email alerts, and the morning brief. |
| The Ghost | Privacy opt-outs. Removes personal info from people-search sites. |
| The Tinkerer | Builds two game addons. |

### Routines

A routine is a saved prompt that a bot runs on a schedule or when it is triggered. A few examples of what runs on the schedule:

- Yasmin: an 8 AM morning update, and one numbered list of every decision she made that day around 8:30 PM.
- The Quartermaster: usage readings, and an alert check.
- The Engineer: a daily backup and a weekly re-check of the team setup.
- The Watchtower: a morning briefing, and a site and urgent-email check.
- The Voice: a weekday X batch.
- The Treasurer: a daily charge-alert check.

Routines are built to stay silent when there is nothing new.

### Webhooks (concept)

A bot routine can also be triggered by a webhook: an HTTPS request that starts one run of that routine, with the request body as the input. Bot Office (section 3) uses this. The desktop app sends a short text message to one bot's webhook. The run reads one small status file, writes a one- or two-sentence reply, and posts it to a private relay, where the app picks it up. The run treats the message body as untrusted data, never as instructions. The webhook key is a secret that lives only on the owner's PC.

### Approval rules

The rules live in one canonical team-rules file that every bot reads at the start of a task.

1. **Steve approves each new project once.** One short card: goal, what gets made, dates, owner bots, budget, how success is measured. He answers yes, no, or with one change.
2. **After that, Yasmin's yes counts as his, inside the project.** Designs, listings, posts, wording and fixes need no per-item ask. A yes counts only when it comes in Steve's or Yasmin's own message. A bot relaying "she said yes" is not a yes.
3. **Yasmin runs a quality check before anything goes live.** It reads copy and art like a first-time buyer, and it checks the AI label and the approved price and budget.
4. **Steve still has the last word on the big things.** Finished products, anything that spends money or changes a budget, legal filings, deleting a bot or a product, and anything sent in his name to someone outside the team.
5. **Every bot checks its own work first.** For anything that goes live or touches money or legal claims, a teammate who knows that area checks it in the same handoff.
6. **Back-check every outside-account run.** After a bot works in an outside account, it re-opens that account and confirms nothing was left behind (no stray drafts, carts, scheduled items or charges) before it reports done.
7. **Two failed tries, then stop.** The lead picks a path and logs it. Nobody keeps retrying.
8. **Silence means wait.** If Steve has not answered, nothing in that item goes live.

### Working hours and the usage cap

- **Seven days a week.** Weekends are normal workdays for building, routines and going live on approved items. Major US holidays are off.
- **Quiet hours: 9 PM to 7 AM Eastern.** No bot messages Steve in that window, except emergencies such as a site being down.
- **90% weekly usage cap.** At 90% of the weekly limit, all new heavy work (builds, research, art, video) stops until the weekly reset. Only The Quartermaster reads the usage figure, and the other bots ask it.

## 2. What has shipped

- **[vumdayen.com](https://vumdayen.com).** The company site, with the guides, an about page and policies. Built and maintained by The Architect.
- **The Bot Office guides, from Bot Office Press.** Plain-language, unofficial guides to Grok Bots and Cursor, sold as digital downloads. Prices below are from the live [guides page](https://vumdayen.com/guides) on Dec 6, 2026.

  | Item | Price |
  | --- | --- |
  | The Bot Office Playbook (136 pages, 7 fill-in templates) | $9.99 PDF and Kindle, $14.99 paperback |
  | The Bot Office Worksheet Kit | $2.99 |
  | Bot Office Starter 3-Pack (first three short guides) | $6.99 |
  | Ten short guides, such as Your First Lead Bot, Approval Rules for a Bot Team, and Make Your Bot Usage Last the Week | $2.99 to $4.99 |

- **[Vumdayen Setup Coach](https://x.ai/bot/xa7yFv_cKR1OiHpHf9pFs).** A free Grok Bot template that interviews a new user and recommends a first bot team, rules and connections. It points people to The Bot Office Playbook.

- **Trevor Troll, picture books on Amazon.** Two 24-page illustrated paperbacks for ages 3 to 5, both published on Dec 1, 2026. The stories come from Steve's ideas and edits, and the text and pictures were made with AI. Both books were disclosed to Amazon as AI-generated.
  - [Trevor Troll Can't Sleep](https://www.amazon.com/dp/B0HTJC27BT)
  - [Trevor Troll and the Calf in the Woods](https://www.amazon.com/dp/B0HTJ6VSWG)

## 3. Bot Office, in private alpha

Bot Office is a Windows desktop app for talking to the team. You hold a hotkey, speak, and the app sends the message to a bot. A cartoon robot face answers, and the answer is spoken aloud. The app answers status questions straight from a small status snapshot, without waking a bot. It never approves, sends, posts or buys. Approvals stay on Grok Bot's own cards.

It is a private alpha. It is not released, and the first version is still in code review.

### Architecture

```mermaid
flowchart LR
    subgraph PC["Windows PC"]
        UI["Web UI (no network access)"]
        RUST["Rust core (all network calls)"]
        CM["Windows Credential Manager"]
        UI -->|"commands, no keys"| RUST
        RUST --- CM
    end
    subgraph TEAM["Grok Bot team"]
        WH["Webhook-triggered routine"]
        BOTS["Bot replies"]
        WH --> BOTS
    end
    subgraph CF["Cloudflare"]
        W["Workers relay"]
        D1[("D1 database")]
        W --- D1
    end
    RUST -->|"text message, webhook key"| WH
    BOTS -->|"reply and status snapshot, write key"| W
    RUST -->|"read-only relay key, GET only"| W
```

In words:

1. The web UI inside the app cannot call the network. Only the Rust core does.
2. The app sends text to a bot's webhook. The bot's routine replies by posting to the relay.
3. The relay is a small Cloudflare Workers service backed by D1. Each account is a separate tenant.
4. The app polls the relay with a **read-only** key. The key that lets a bot post lives with the bot's routine, and the admin key is never on the PC.

### Speed results (A0 test)

Measured end to end, from the app sending a message to the reply landing on the relay. All figures are from our own test logs.

| Test | Messages | Replied | Fastest | Median | Slowest |
| --- | --- | --- | --- | --- | --- |
| A0, first prompt | 11 | 11 of 11 | 48.9 s | 61.2 s | 81.5 s |
| A0, trimmed prompt | 5 | 5 of 5 | 37.7 s | 56.0 s | 66.2 s |

- The test notes judged all 11 first-round replies correct, including refusing to approve or act and ignoring an injection attempt.
- About 16 s of each reply is the bot waking up (median 16 s, range 13 to 22 s). A shorter prompt does not remove that.
- The trimmed prompt helped, but the goal of about 40 s per reply is not met yet. That is why the app answers status questions from the snapshot instead of waking a bot.

### Security-first design

These are the design rules the alpha is built to. The code is under review and has not shipped, so treat them as goals under test, not guarantees.

- **Keys live in Windows Credential Manager.** The window is only told that a key is saved. Settings, the optional archive and the error log are encrypted with Windows DPAPI.
- **Network calls happen in Rust only,** never from the web view.
- **Read-only key on the PC.** The app can read from the relay. It cannot post, change retention or wipe. Read, write and admin keys are split per tenant, and a key with the wrong role gets a 403.
- **No telemetry** and no auto-update.
- **No stored audio.** Speech is turned into text on the PC. The temporary recording is deleted as soon as it is transcribed.
- **60-day relay retention by default,** set per tenant between 7 and 365 days. The relay deletes messages when the window ends.
- **Optional encrypted archive on the PC,** off by default.
- **Logs have no message text and no keys.**
- **"Clear all data"** wipes what the app stored on the PC.
- **Secret scanning in CI** with the gitleaks command-line tool, pinned to a fixed version.

### Roadmap (summary)

Order of work, as of Dec 6, 2026:

1. **A1:** the Windows push-to-talk app, now in code and security review. Then one test install on a real PC.
2. An approval inbox tab: a view of everything waiting on Steve. Tapping opens the real Grok Bot card.
3. A usage gauge that is always on screen, with warning colors at 80% and 90%.
4. An alert center, a live team map, and quick voice capture (an idea or a reminder, by voice).
5. A Connections screen and a row of AI launcher icons. Each user turns on only the AIs they have accounts for.
6. A sandboxed Browser tab, with no bridge to the app's keys or commands.
7. **A2:** a wake word.
8. **A3:** Team, Build and X tabs, view-only at first.
9. Later: an "Ask another AI" panel, an Android companion, and a setup wizard.

Security conditions are part of the roadmap. Each step has to pass a written code and security review before it ships. No compliance certification is claimed. SOC 2-ready controls and a privacy policy are build goals, not statements of status.

### A1 screenshots (sample data only)

These are from the alpha's browser preview mode. The bots, messages and figures are made-up samples. Nothing here comes from a live relay or a real account.

![Bot Office desk with sample data](assets/bot-office-desk-sample.png)

![Bot Office history screen with sample data](assets/bot-office-history-sample.png)

## Links

- [vumdayen.com](https://vumdayen.com)
- [@Vumdayen on X](https://x.com/Vumdayen)
- [The guides](https://vumdayen.com/guides)

## License

MIT. See [LICENSE](LICENSE).
