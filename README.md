# Vultr Pay As You Go Pricing Explained: How Hourly Billing Works, Plan Costs Compared & Hidden Charges to Watch (Full Pricing Table & New User Credits)

Last Tuesday at 2 a.m., a developer named Marco spun up a Vultr instance to test a Docker image. He ran it for forty minutes, hit a bug, destroyed the box, and went to bed. His invoice for that little experiment: about one and a half cents. That tiny number is the whole pitch behind Vultr pay as you go pricing, and it's also where most of the confusion starts.

**Vultr pay as you go pricing** is a usage-based billing model where cloud compute instances are charged by the hour, up to a monthly cap, so you only pay for the time a server exists — not a flat subscription. Below the surface, though, the math has a few wrinkles (a 672-hour cap, stopped-instance gotchas, bandwidth overages) that decide whether you actually save money or quietly double your bill.

Let's walk through it the way I wish someone had explained it to me before I deployed my first VM.

## How Vultr Pay As You Go Billing Actually Works

Here's the core mechanic, straight from Vultr's own FAQ: every server on your account is billed hourly, and the hourly rate is the monthly price divided by 672 hours (which is 28 days). If your server stays online longer than 672 hours in a calendar month, you stop accumulating hourly charges and just pay the flat monthly rate. Invoices land on the 1st of every month.

That 672-hour number is the part that trips people up. A real month has 730 or 744 hours, depending on the month. Vultr caps you at 672, which means in a 31-day month you effectively get 3 days free. Nice. But it also means the "monthly" price you see on the pricing page is really a 28-day price, and the hourly rate is derived from that.

> "It doesn't matter if you are actively using the server or not — the server is sitting there taking up VULTR resources. Unless you destroy the server, you will continue to be billed per hour up to the monthly maximum." — a Reddit user explaining the model on r/webhosting.

So here's the rule that saves real money: **destroy, don't stop.** Powering down an instance keeps it reserving your RAM, SSD, IP, and vCPU. You keep paying. The DESTROY button is the only thing that ends the meter. One Trustpilot reviewer reported discovering months of charges on instances they assumed were "paused." Don't be that person.

There's a small exception worth knowing: Vultr's newer VX1 dedicated-EPYC tier and all GPU plans bill on a 730-hour monthly average instead of the 672-hour cap, according to independent pricing analysis from checkthat.ai. That means a 31-day month costs roughly 8.5% more than a 28-day month on those tiers. Slight variance, but it's there.

**In plain terms:** Vultr charges you by the hour until you hit the monthly cap, then it's flat. Stop = still paying. Destroy = meter stops. That's 90% of what you need to remember.

👉 [Compare all Vultr plans and current pricing](https://www.vultr.com/pricing/?ref=9738262-9J)

## Vultr Cloud Compute Pay As You Go Pricing Plans (Shared CPU)

Cloud Compute is the shared-CPU tier — you're on a host with other tenants, which keeps prices low. According to Vultr's official pricing page, there are four sub-tiers here, each aimed at different workloads.

**Regular Performance** runs on previous-generation Intel CPUs and regular SSDs. The headline $2.50/mo plan is IPv6-only, which is fine for tinkering behind a CDN but useless for most production apps that need an IPv4 address. Real entry price for IPv4 is $3.50/mo.

| vCPU | RAM | Storage | Bandwidth | Monthly | Hourly | IPv4 | Buy |
|------|-----|---------|-----------|---------|--------|------|-----|
| 1 | 0.5 GB | 10 GB | 0.5 TB | $2.50 | $0.004 | No (IPv6 only) |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 | 0.5 GB | 10 GB | 0.5 TB | $3.50 | $0.005 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 | 1 GB | 25 GB | 1 TB | $5 | $0.007 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 | 2 GB | 55 GB | 2 TB | $10 | $0.015 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 2 GB | 65 GB | 3 TB | $15 | $0.022 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 4 GB | 80 GB | 3 TB | $20 | $0.030 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 | 8 GB | 160 GB | 4 TB | $40 | $0.060 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 6 | 16 GB | 320 GB | 5 TB | $80 | $0.119 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 | 32 GB | 640 GB | 6 TB | $160 | $0.238 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 16 | 64 GB | 1280 GB | 10 TB | $320 | $0.476 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 24 | 96 GB | 1600 GB | 15 TB | $640 | $0.952 | Yes |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**High Performance (AMD EPYC and Intel Xeon)** uses NVMe SSDs and newer CPUs. Both AMD and Intel lines are priced identically and run from $6/mo up to $144/mo for a 12 vCPU / 24 GB box. Good for dev/test, small databases, anything that wants faster disk I/O than the Regular tier.

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 1 GB | 25 GB | 2 TB | $6 | $0.009 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 1 | 2 GB | 50 GB | 3 TB | $12 | $0.018 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 2 GB | 60 GB | 4 TB | $18 | $0.027 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 2 | 4 GB | 100 GB | 5 TB | $24 | $0.036 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 | 8 GB | 180 GB | 6 TB | $48 | $0.071 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 4 | 12 GB | 260 GB | 7 TB | $72 | $0.107 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 8 | 16 GB | 350 GB | 8 TB | $96 | $0.143 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |
| 12 | 24 GB | 500 GB | 12 TB | $144 | $0.214 |  [Get this plan](https://www.vultr.com/products/cloud-compute/?ref=9738262-9J) |

**High Frequency** sits on 3GHz+ Intel Xeon CPUs with NVMe. It's the pick for CMS sites, small game servers, and latency-sensitive work. Range is $6/mo to $256/mo.

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 1 GB | 32 GB | 1 TB | $6 | $0.009 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 1 | 2 GB | 64 GB | 2 TB | $12 | $0.018 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 2 | 2 GB | 80 GB | 3 TB | $18 | $0.027 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 2 | 4 GB | 128 GB | 3 TB | $24 | $0.036 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 3 | 8 GB | 256 GB | 4 TB | $48 | $0.071 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 4 | 16 GB | 384 GB | 5 TB | $96 | $0.143 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 6 | 24 GB | 448 GB | 6 TB | $144 | $0.214 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 8 | 32 GB | 512 GB | 7 TB | $192 | $0.286 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |
| 12 | 48 GB | 768 GB | 8 TB | $256 | $0.381 |  [Get this plan](https://www.vultr.com/products/high-frequency-compute/?ref=9738262-9J) |

A quick honest note: most people should not pick the $2.50 sandbox. It's IPv6-only, capped at 2 instances per account, and blocked from API automation. The $3.50 plan lifts you to IPv4 and 5 instances. For anything real, the $5 or $6 High Performance plan is the genuine starting line.

## Optimized Cloud Compute Plans (Dedicated vCPU)

Optimized Cloud Compute is the dedicated-CPU tier — no noisy neighbors, the whole vCPU is yours. Vultr's product page is explicit that these run on "fully dedicated, new generation AMD EPYC vCPUs." This is where businesses land when shared CPU isn't cutting it.

**General Purpose** is the typical starting point: balanced CPU, RAM, NVMe. Good for web/app servers, e-commerce, game servers, streaming, API serving, relational databases.

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 4 GB | 30 GB | 4 TB | $30 | $0.045 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 2 | 8 GB | 50 GB | 5 TB | $60 | $0.089 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 4 | 16 GB | 80 GB | 6 TB | $120 | $0.179 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 8 | 32 GB | 160 GB | 7 TB | $240 | $0.357 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 16 | 64 GB | 320 GB | 8 TB | $480 | $0.714 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 24 | 96 GB | 480 GB | 9 TB | $720 | $1.071 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 32 | 128 GB | 640 GB | 9 TB | $960 | $1.429 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 40 | 160 GB | 768 GB | 10 TB | $1,200 | $1.786 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 64 | 192 GB | 960 GB | 11 TB | $1,920 | $2.857 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 96 | 256 GB | 1280 GB | 12 TB | $3,840 | $5.714 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |

**CPU Optimized** skews toward compute-bound jobs — video encoding, batch processing, CI/CD, HPC, analytics, ad serving.

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 2 GB | 25 GB | 4 TB | $28 | $0.042 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 2 | 4 GB | 50 GB | 5 TB | $40 | $0.060 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 2 | 4 GB | 75 GB | 5 TB | $45 | $0.067 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 4 | 8 GB | 75 GB | 6 TB | $80 | $0.119 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 4 | 8 GB | 150 GB | 6 TB | $90 | $0.134 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 8 | 16 GB | 150 GB | 7 TB | $160 | $0.238 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 8 | 16 GB | 300 GB | 7 TB | $180 | $0.268 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 16 | 32 GB | 300 GB | 8 TB | $320 | $0.476 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 16 | 32 GB | 500 GB | 8 TB | $360 | $0.536 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 32 | 64 GB | 500 GB | 9 TB | $640 | $0.952 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 32 | 64 GB | 1000 GB | 10 TB | $720 | $1.071 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |

**Memory Optimized** is for RAM-hungry workloads — open-source databases (MySQL), in-memory caches (Memcached, Redis), real-time analytics. Pricing runs from $40/mo to $1,565/mo across 17 configurations (the full list is on Vultr's pricing page; the entry and exit points are below).

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 8 GB | 50 GB | 5 TB | $40 | $0.060 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 2 | 16 GB | 100 GB | 6 TB | $80 | $0.119 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 4 | 32 GB | 400 GB | 8 TB | $250 | $0.372 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 16 | 128 GB | 3200 GB | 10 TB | $1,000 | $1.488 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 32 | 256 GB | 3200 GB | 12 TB | $1,565 | $2.329 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |

**Storage Optimized** packs large NVMe capacity for non-relational databases (Cassandra, MongoDB) and high-frequency OLTP. Range is $75/mo to $2,000/mo.

| vCPU | RAM | Storage (NVMe) | Bandwidth | Monthly | Hourly | Buy |
|------|-----|----------------|-----------|---------|--------|-----|
| 1 | 8 GB | 150 GB | 4 TB | $75 | $0.112 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 2 | 16 GB | 320 GB | 6 TB | $125 | $0.186 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 4 | 32 GB | 640 GB | 7 TB | $250 | $0.372 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 16 | 128 GB | 3840 GB | 9 TB | $1,240 | $1.845 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |
| 32 | 256 GB | 5760 GB | 12 TB | $2,000 | $2.976 |  [Get this plan](https://www.vultr.com/products/optimized-cloud-compute/?ref=9738262-9J) |

For GPU workloads, Vultr sells fractional and full NVIDIA cards on demand. According to independent GPU pricing tracker getdeploying.com, current on-demand rates include the NVIDIA L40S at $1.67/GPU/hr, A40 at $1.71/GPU/hr, and A16 at $0.47/GPU/hr. Flagship bare-metal GPU configs are pricier: an 8× H100 SXM box runs about $19.988/hr ($13,432/mo), and the GH200 lands at $4.335/hr. These bill on actual calendar hours, not the 672 cap.

👉 [Explore Vultr GPU and bare-metal options](https://www.vultr.com/products/cloud-gpu/?ref=9738262-9J)

## Hidden Costs & Billing Traps to Watch

This is where the story gets real. Vultr's headline prices are honest, but the bill you actually pay can drift higher in ways that surprise first-timers.

- **Stopped instances keep billing.** Power-off ≠ free. RAM, SSD, IP, and vCPU stay reserved. Destroy is the only off switch.
- **Automated backups add 20%** to the base instance price, on both hourly and monthly rates. A $20/mo plan becomes $24/mo with backups on.
- **Snapshots cost $0.05/GB/month.** A 100 GB snapshot is $5/mo. Maintaining a library of pre-deploy snapshots quietly adds up.
- **Bandwidth overage is $0.01/GB globally**, after your pooled allowance. You get 2 TB/month free at the account level, plus each instance's included allocation. The catch: bandwidth is enforced hourly, so a single traffic spike in one hour can trigger overage even if your monthly total is under quota.
- **Reserved IPv4 addresses** run $3/month each.
- **Windows licenses** add $16–$128/month depending on instance size — at the entry tier that's a 60–160% overhead on the base price.
- **DDoS Protection** is $10/month per instance. DigitalOcean includes equivalent protection free, which matters in head-to-head comparisons.

A useful rule of thumb from the pricing analysis site checkthat.ai: a $24/month "base" instance becomes roughly $64/month once you add the production essentials (backups, DDoS, load balancer, managed DB). That's a 167% increase over headline pricing. Not a scam — just the difference between "what the box costs" and "what a real deployment costs."

Honest math helps here. If you run a $6/mo High Performance instance 24/7, you pay $6/mo flat (you hit the cap fast). If you only need it for 100 hours of testing across a month, you pay 100 × $0.009 = $0.90. The win is in the short-lived workloads. The loss is in forgetting to destroy things.

## Vultr vs DigitalOcean vs Hetzner: Pricing Comparison

How does Vultr pay as you go pricing stack up against the obvious alternatives? I pulled numbers from Vultr's own comparison page, DigitalOcean's published pricing, and aggregated third-party benchmarks.

| Provider | Entry Price (IPv4) | 2 vCPU / 4 GB Tier | GPU Options | Free DDoS |
|----------|-------------------|--------------------|-------------|-----------|
| Vultr | $3.50/mo | $20/mo | A100, H100, L40S, MI300X | No ($10/mo) |
| DigitalOcean | $4.00/mo | $24/mo | None | Yes (included) |
| Linode/Akamai | $5.00/mo | $24/mo | None | Yes (included) |
| AWS Lightsail | $5.00/mo | $20/mo | Via EC2 only | Limited |
| Hetzner | ~$4.50/mo | ~$15/mo | Limited | Yes |

Vultr itself claims its prices run "20–40% lower than DigitalOcean's, without sacrificing performance." That marketing line holds at the entry level and on raw compute, but the advantage shrinks once you add the things DigitalOcean throws in for free. Hetzner is the cheapest on raw compute across the board — a 4 vCPU / 16 GB box runs ~$30/mo on Hetzner versus $96/mo on Vultr High Frequency — but Hetzner has fewer managed services and far fewer global regions.

Where Vultr genuinely wins is GPU availability and global reach. Neither DigitalOcean nor Linode offers native GPU instances, and Vultr operates 32 data center regions across six continents, with over 45 million cloud servers launched to date (per Vultr's official product page). For ML training or multi-region latency optimization, that combination is hard to match without going to a hyperscaler.

## New User Credits & Promotions

Vultr runs several new-customer promos that stack well with the pay-as-you-go model — you can burn the credit on hourly usage and decide whether the platform fits before paying out of pocket.

According to Vultr's official coupons page, current offers include:

- **$300 free credit** (promo code `FLY300VULTR`) — 30-day validity, new users only
- **$250 free credit** (promo code `250VULTRFLY`) — 30-day validity, new users only
- **$200 free credit** (promo code `FLYTWOHUNDRED`) — 30-day validity, new users only
- **Double your first deposit** — Vultr matches dollar-for-dollar up to $100

The fine print matters: promotional credit applies to select products only, can't be combined with other offers, and credits expire. One Reddit user on r/selfhosted warned that promo credits should be treated as "short trial credits, not free long-term hosting." Sound advice. A $300 credit at the $6/mo High Performance rate buys you roughly 50 full months of a single instance, or — more realistically — about 33,000 hours of testing across whatever configs you want to spin up and destroy.

You'll need a valid credit card or PayPal linked to the account to redeem any promo. Vultr's FAQ is explicit that one promo per user applies.

👉 [Claim your new-user credit and start with $300 free](https://www.vultr.com/coupons/?ref=9738262-9J)

## How to Sign Up & Deploy Your First Pay-As-You-Go Instance

The signup flow is straightforward but has a verification step that catches some people off guard. Here are the steps:

1. **Create your account** with a valid email and password at the Vultr signup page (use a promo code during signup where prompted).
2. **Verify your email** through the confirmation link sent to your inbox.
3. **Add a payment method** — credit card (Visa, Mastercard, Amex, Discover, JCB), PayPal, Alipay, UnionPay, or crypto via BitPay. A small temporary authorization hold will appear on your card; it's not a charge and expires within a few days.
4. **Complete identity verification** if prompted. Some users report being asked for government-issued ID and a selfie holding the ID, particularly on first payment. Allow a few days for resolution.
5. **Deploy your first instance** from the Products → Cloud Compute page. Pick a region (32 to choose from), a plan tier, an OS or one-click app, and click Deploy Now.
6. **Monitor your hourly spend** in the Billing tab. Charges accumulate in real time and invoice on the 1st of each month.
7. **Destroy instances you no longer need.** Not stop — destroy. This is the single most important habit for keeping pay-as-you-go cheap.

If you only need a box for an hour, the math is unbeatable. If you're going to run something 24/7 for a year, pay-as-you-go and a flat monthly rate end up identical past the 672-hour cap.

## Trust Signals: What Real Users and Reviewers Say

Independent signal first: on the G2 review platform, Vultr holds a 4.3/5 rating from a technical audience — the people who self-manage infrastructure and tolerate the DIY model. On Trustpilot, the broader audience rates Vultr around 1.8/5 across roughly 541 reviews (per aggregator checkthat.ai), with complaints clustering around support response times and account verification friction rather than the product itself. The split tells you who Vultr is built for.

On the compliance side, Vultr's official Optimized Compute page lists HIPAA, SOC 2+, and ISO 27001 certifications — the same posture you'd expect from a hyperscaler, and a real consideration for regulated workloads. Founded in 2014, the company has been operating core cloud infrastructure for over a decade.

From the user side, Reddit commentary on r/webhosting sums up the value prop well: "It's pay as you go billing at its best. If you want to spin up a VPS to do a few hours of testing you can do that and then destroy it. You pay only for the few hours you used the VPS, not for an entire month or even an entire day." That's the whole pitch in one sentence.

The honest caveat, also from a Reddit user: "Saving the $20/mo looks great on the P&L sheet until I lose a Saturday morning debugging a PHP worker issue. It's less about 'can I fix it' and more about 'do I want to fix it right now.'" If you need responsive support during outages, the savings may not be worth it. If you can absorb occasional troubleshooting overhead, they are.

## FAQ: Vultr Pay As You Go Pricing

**Is Vultr really pay as you go?**

Yes. Every instance is billed hourly up to a monthly cap. The hourly rate is the monthly price divided by 672 hours. Past 672 hours in a calendar month, you pay only the flat monthly rate. You can deploy and destroy instances on demand with no contract.

**Does Vultr charge for stopped instances?**

Yes. Stopped instances continue to reserve CPU, RAM, SSD, and IP resources, so they keep billing at the hourly rate until you destroy them. The only way to stop charges is to use the DESTROY button in the customer portal.

**What is the cheapest Vultr plan?**

The advertised cheapest plan is $2.50/month for 1 vCPU, 0.5 GB RAM, 10 GB SSD, IPv6-only. For an IPv4 address, the minimum is $3.50/month. Most production workloads realistically start at the $5–$6/month tier.

**How is bandwidth billed on Vultr?**

Each account gets 2 TB of free outbound bandwidth per month, pooled across all instances. Each instance also includes its own bandwidth allocation. Egress beyond the pooled allowance is billed at $0.01/GB globally. Inbound traffic is free. Bandwidth is enforced hourly, not just at month-end.

**Does Vultr offer a free tier?**

Vultr runs a Free Tier program with a 1 vCPU / 512 MB / 10 GB SSD instance, granted on a randomized weighted-score basis to eligible applicants. There's also a separate promotional credit offer (up to $300 free credit for new users with code `FLY300VULTR`) that functions as a 30-day trial rather than a permanent free tier.

**Can I get a refund on Vultr?**

No. Vultr's policy is "no refunds issued on any payment." Deposits and promo credits are non-refundable. This is why starting with the free credit promo is the safer way to test the platform.

## The Bottom Line

Vultr pay as you go pricing is genuinely cheap for the right use case: short-lived test boxes, burst workloads, GPU experimentation, multi-region deployments, and dev environments that get torn down nightly. The hourly math is honest, the 672-hour cap is generous, and the new-user credits let you trial the platform with real money on the line.

Where it stings is the gotchas: stopped-instance billing, hourly bandwidth enforcement, 20% backup premiums, and DDoS protection that competitors include free. Add the production essentials and a $24/mo box becomes a $64/mo stack. Know that going in, budget for it, and the pricing model works in your favor.

If you can self-serve your infrastructure and you're disciplined about destroying what you don't use, Vultr is one of the best price-to-performance clouds outside the hyperscalers. If you need white-glove support and predictable flat billing, look elsewhere.

👉 [Start with $300 free credit and deploy your first Vultr instance](https://www.vultr.com/?ref=9738262-9J)

👉 [Compare every Vultr plan and current price side by side](https://www.vultr.com/pricing/?ref=9738262-9J)
