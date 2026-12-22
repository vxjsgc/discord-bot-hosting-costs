# Cheapest Discord Bot Hosting Reddit Keeps Asking About: Free vs $3.39 vs $8.99 a Month, the 4-Day Renewal Trap, and When a $35 Raspberry Pi Wins

One small bot can run for **$0 a month** on Bot-Hosting.net's free tier: 256 MB of RAM, one deployment, hourly backups, no card required. What that $0 costs you is a manual renewal every four days, and if you forget once, the bot drops offline. The moment other people depend on your bot, **$3.39/month** for Starter+ ($33.90/year, two months free) is the cheapest tier you don't have to babysit.

Those two options answer the question for most people. Below is the full plan lineup with prices pulled on 21 December 2026, the costs that never appear on the pricing page, how this compares to the $1/month hosts and free tiers Reddit keeps naming, and the cases where you should close the tab and put a Raspberry Pi on your desk instead.

> **Pick in 30 seconds**
> - Hobby bot, one server, you're around to click renew → **Free, $0/month**
> - A bot your community relies on, or two or more bots → **Starter+, $3.39/mo or $33.90/yr**
> - Music bot with Lavalink, several bots, or you actually need 8 GB of RAM → **Pro, $8.99/mo or $89.90/yr**
> - You need root on a real VPS, or a forgotten renewal would be a disaster → wrong host; a $5 VPS or a home Pi fits better
>
> 👉 [Start on the free tier, no card required](https://bot-hosting.net/pricing?aff=vipgo)

## Every plan on the pricing page, with the numbers that matter

Seven catalog plans sit between free and enterprise, plus a custom build above them. For a Discord bot, the decision is almost always between the first, third and fifth rows.

| Plan | RAM / CPU | Disk / deployments | Backups | Price (excl. tax) | Sign up |
| --- | --- | --- | --- | --- | --- |
| Free | 256 MB / 25% | 512 MB / 1 | Hourly, 24 h history | **$0** | [Free plan](https://bot-hosting.net/pricing?aff=vipgo) |
| Starter | 1 GB / — | — / 2 | — | Regional, at checkout | [Starter](https://bot-hosting.net/pricing?aff=vipgo) |
| Starter+ | 2 GB / 100% | 8 GB / 4 | Every 15 min, 7 days | **$3.39/mo** or $33.90/yr | [Starter+](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo) |
| Advanced | — | — | — | Regional, at checkout | [Advanced](https://bot-hosting.net/pricing?aff=vipgo) |
| Pro | 8 GB / 250% | 25 GB / 12 | Every minute, 30 days | **$8.99/mo** or $89.90/yr | [Pro](https://bot-hosting.net/start?tier=pro&interval=month&aff=vipgo) |
| Pro+ | — | — | — | Regional, at checkout | [Pro+](https://bot-hosting.net/pricing?aff=vipgo) |
| Enterprise | Per-deployment limits | — | Up to 90 days | Regional, at checkout | [Enterprise](https://bot-hosting.net/pricing?aff=vipgo) |
| Custom | 21–64 GB, resizable | Scales with RAM | Up to 90 days | Full price in every zone | [Build a custom plan](https://bot-hosting.net/pricing?aff=vipgo) |

Dashes mark tiers whose resource figures are itemised in the seven-plan comparison on the pricing page. The free and paid tiers above are the ones that decide a single-bot purchase.

Two mechanics change how you should read that table. RAM, CPU and storage are **one pool shared across all deployments**, not a fixed slice per bot, so 2 GB on Starter+ split across four bots is a real option. And every plan, including the free one, includes isolated containers, no idle sleep, auto-restart on crash, a file manager with SFTP and GitHub deploys, one-click MySQL/PostgreSQL/MongoDB/Redis, a console with logs and metrics, environment variables, static IPs, and any runtime you want: Node, Python, Java, PHP, Go, Rust, C++, Lua or Bun.

## What the free tier really limits

The free container is 256 MB of RAM at 25% CPU, 512 MB of disk, one deployment, and backups every hour with 24 hours of history. No card, and no sleep timer parking your process.

That is enough for the kind of bot that shows up in these threads, like the one a Reddit developer built to time out a member who pings all staff eight times a day. A single-file discord.py or discord.js bot handling a few dozen commands and one server's worth of events runs inside 256 MB without complaint.

What it won't carry: a music bot, anything running Lavalink, image processing, or a bot that keeps a growing local database. One deployment is also a hard ceiling; you can't run a second bot to test a rewrite next to the live one.

The renewal rule is the part people miss. **The free plan has to be renewed manually every four days** from the dashboard. That's roughly 91 clicks a year, and every one of them is a chance to be on holiday, asleep, or just forgetful while your bot is offline. Hourly backups don't help you if the container itself has expired.

## Starter+ at $3.39: the cheapest tier that stays up without you

Starter+ gives you 2 GB of RAM, a full 100% CPU share, 8 GB of disk and four deployments, with backups every 15 minutes and seven days of history. Nothing needs renewing.

The annual price is where the maths gets easy: **$33.90 a year instead of $40.68**, because a yearly plan bills 10 months for 12. That works out to about $2.83/month, and the second year renews at the same $33.90 rather than jumping to a higher rate.

There's also a documented first-payment discount worth knowing about before you check out. Signing up through a referral link, or entering a referral code before you pay anything, takes **30% off the first payment**. On the annual Starter+ plan that's $23.73 for year one instead of $33.90. The referral discount takes priority over seasonal promo codes and the two don't stack, so if you have both, use the referral.

Four deployments is the underrated part. One bot for moderation, one for scheduled posts, one test build, one spare: all inside a single $3.39 subscription rather than four separate bills.

👉 [Check the current Starter+ price and start a container](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo)

## Pro at $8.99: buy it for RAM, not for the badge

Pro is 8 GB of RAM, 250% CPU, 25 GB of disk and 12 deployments, with backups every minute and 30 days of history, plus priority support. Monthly it's $8.99; annually $89.90, which is $17.98 less than paying month to month and lands at roughly $7.49/month.

The honest test is whether you'll use the RAM. A text bot in a handful of servers won't get near 2 GB, and Pro's extra headroom buys you nothing. Music bots running Lavalink, bots serving many guilds with per-server state, or a setup where you're also hosting a small API and a database alongside the bot will hit the 2 GB ceiling and should skip straight here. If you're weighing Starter+ against Pro for a single lightweight bot, the $5.60 monthly difference is money you can keep.

Above Pro sit Pro+ and Enterprise, and past that you configure a Custom plan from 21 to 64 GB of RAM with CPU, storage and deployments scaled to match, resizable at any time with prorating. That's fleet territory.

## Costs and rules that aren't on the plan cards

**Tax is extra.** Every price on the pricing page is quoted excluding tax, and the checkout total is what you actually pay. Budget a little above the headline.

**Your price depends on where you are.** Bot-Hosting sets a zone from the country you last signed in from, the country you're connecting from, and the countries of the cards you've paid with, and the most expensive of those wins. A VPN never lowers the price, so don't plan a purchase around one. Custom plans are sold at full price in every zone, with no regional adjustment.

**Crypto pays in euros.** Card subscriptions are managed monthly or yearly from the dashboard; crypto is billed in euros and confirmed within a few minutes.

**There's no annual lock-in.** Plans and billing are managed in the dashboard and you can switch at any time, so starting small and upgrading later costs you nothing extra.

👉 [Compare all seven plans before you pick a tier](https://bot-hosting.net/pricing?aff=vipgo)

## How it compares to the $1 hosts and free tiers from those threads

The most-upvoted answer in every one of these Reddit threads is to run the bot on a Raspberry Pi. The maths is real: a Pi 4 starts around $35, an older model handles a Discord bot fine, and after the hardware there's no monthly bill. You're paying instead in home-uptime risk, a dynamic IP to work around, and an evening of setup. If your bot serves one friend group and your router is stable, that's genuinely the cheapest route over two years.

Among paid hosts, Bot-Hosting is not the absolute cheapest. Sparked Host's entry bot plan is listed at $1.00/month for 512 MB of RAM and 0.5 vCPU, and Cybrancee's entry tier at $1.99/month for 512 MB with a wide spread of locations and a long money-back window. Both undercut Starter+ on paper. What neither gives you is a $0 tier with hourly backups and no card, which is the actual reason to start here: you can run a real bot for a month, see whether 256 MB holds, and only then decide whether $1 or $3.39 a month is the right spend.

Free options exist too. Oracle's always-free tier gives 1 GB of RAM and Reddit users report running several bots on one instance, though capacity and account approval are unpredictable. Render's free web-service tier can host a bot on the backend if you keep it pinged, at the cost of occasional restarts. If your bot only answers slash commands, a Cloudflare Workers setup can be free, but anything needing a persistent gateway connection isn't a fit. All three trade reliability and setup time for the $0.

## Who should not buy this

- **You want a VPS with root.** These are managed containers. If you need SSH, systemd or a second service on the same box, a $5 VPS from any major provider is the right purchase.
- **Your bot can never drop and you won't remember renewals.** Stay away from the free tier; either pay for Starter+ or host at home where you control the power.
- **You need more than 8 GB cheaply.** At that point the per-GB price of a VPS beats any bot-specific host, including this one.

## Questions that come up in every thread

**Does the free plan need a credit card?** No. You renew it manually every four days from the dashboard, and that's the only obligation.

**Can I run more than one bot?** One deployment on free, four on Starter+, twelve on Pro. Because resources are pooled, several small bots can share one plan as long as the total stays inside the RAM and CPU you bought.

**Will the bot go to sleep when idle?** No. Containers stay up around the clock on every tier, including free.

**Which languages work?** Any runtime: Python, Node, Java, PHP, Go, Rust, C++, Lua or Bun. Python-first setups aren't penalised.

**Can I move up later without losing the annual discount?** Plans are switched from the dashboard at any time. Paying yearly gives you 10 months of billing for 12, so the saving is on the term you buy, not a one-off coupon.

**Do I need to enter a promo code at a specific step?** Yes. Promotion codes are typed on the card payment page, and only when no other discount is already applied.

## The decision, in one paragraph per reader

Running one small bot for a community you're online for: take the free tier and spend nothing. Its only real cost is 91 renewals a year. Running a bot other people notice when it dies: Starter+ at $3.39/month, or $33.90 for the year, and use a referral code before your first payment to cut 30% off it. Running music, a fleet, or anything that needs more than 2 GB: Pro annually at $89.90. Running this because you want a server you can tinker with: buy the $5 VPS.

Before you pay, confirm three things at checkout: the total including tax, the currency and zone your price is being calculated in, and whether a referral code is applied to the first payment rather than a seasonal code that would override it. Then pick the smallest tier that fits the bot you have today, not the one you might write next year.

👉 [Open the free container and test your bot on 256 MB first](https://bot-hosting.net/pricing?aff=vipgo)
