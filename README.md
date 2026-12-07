# Firecrawl G2 Reviews: What's Behind the 4.7 Rating, What Do Users Complain About Most, and How Many Credits Do You Actually Need? (All 6 Plans Priced)

Firecrawl's G2 score depends on who is counting. The company's own customers page advertises **4.7 out of 5 from 1,000+ reviews**; the third-party directory aiagentschoice, on a page last verified 8 November 2026, records **4.6 from 698 reviews**; the AWS Marketplace listing displays **1,850 reviews**, supplied by G2. Three scopes, three counts, roughly the same verdict.

The reviews themselves agree on two things. People praise the Markdown output and the MCP connector that puts Firecrawl inside Claude within minutes. The complaint that recurs in nearly every critical review is credits: they burn faster than buyers expect, and on the free plan they end with an HTTP 402 and no fallback.

What follows covers all six plans and what they really cost, the per-feature credit rates that determine your bill, and which tier fits which workload.

## Quick verdict before the details

> **Testing an idea?** Take the free plan. 1,000 credits a month, no credit card. One G2 reviewer stretched that to roughly 15 days of normal research work.
>
> **Scraping daily for a small team?** Standard, **$99/month or $83/month billed annually**, for 100,000 credits. Hobby's credits cost nearly four times as much each.
>
> **Archiving whole sites or refreshing a large dataset?** Growth, **$399/month or $333/month billed annually**, for 500,000 credits.

👉 [See the current Firecrawl plans and pricing](https://firecrawl.link/frvps)

## All six plans, and why you'll see two different price lists

| Plan | Credits per month | Billed monthly | Billed annually | Get started |
| --- | --- | --- | --- | --- |
| Free | 1,000 (2 concurrent requests) | $0 | — | [Start on the free plan](https://firecrawl.link/frvps) |
| Hobby | 5,000 | $19 | $190/yr ($16/mo) | [Open Hobby](https://firecrawl.link/frvps) |
| Standard | 100,000 | $99 | $990/yr ($83/mo) | [Open Standard](https://firecrawl.link/frvps) |
| Growth | 500,000 | $399 | $3,990/yr ($333/mo) | [Open Growth](https://firecrawl.link/frvps) |
| Scale | 1,000,000 (100 concurrent requests) | $749 | $7,190/yr ($599/mo) | [Open Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom credits and concurrency | Contact sales | Contact sales | [Ask about Enterprise](https://firecrawl.link/frvps) |

If you checked G2's pricing page first, you probably saw $16, $83, $333 and $599 and assumed those were the list prices. They are the annual rate divided by twelve: $190/12 is $15.83, $990/12 is $82.50, $3,990/12 is $332.50, and $7,190/12 is $599.17, which is what a directory rounding to whole dollars prints. Firecrawl's own pricing page lists both, framing the difference as **16.7% saved on Hobby, Standard and Growth, and 20% on Scale**. Pay month to month and the numbers are $19, $99, $399 and $749.

Free covers 1,000 credits monthly with no card. Enterprise is quoted, and it is also the only tier where zero data retention, SSO and SCIM appear.

## What reviewers actually praise

### Markdown that goes straight into a model

This is the single most repeated compliment across G2 and AWS Marketplace reviews. Pages come back with navigation and boilerplate already stripped, so the text can be piped into an LLM without a cleanup pass. One G2 reviewer put it plainly: "In months of daily use I have not seen a single mangled or half-rendered document," including vendor advisories and analyst PDFs.

### Pages that defeat other scrapers

A reviewer working on SEO for a healthcare software company in Spain and Latin America named government sites that "simply would not load with other tools" — Mexico's Chamber of Deputies and Colombia's Ministry of Health among them — and said Firecrawl returned clean, readable text every time. An AWS Marketplace reviewer reported that a paid scraper returned 100 listings per run and needed chained runs, while Firecrawl read all 366 listings plus each detail page on the first full run.

Reliability numbers show up in reviews too: one user's Usage page displayed a 99.6% success rate, another reported more than 5,400 successful jobs over 30 days at about 98.8%.

### The MCP connector

Several reviewers describe the same experience: adding Firecrawl as an OAuth connector inside Claude, no API key to manage, done in minutes. One called out that non-developers on the team could set it up. For teams already running Claude or Codex, that path is faster than wiring the REST API.

Reviews dated 3 to 5 December 2026 on G2, and 27 November on AWS Marketplace, show the comment section is still actively used, not frozen at launch.

## The complaint that runs through every critical review

Credits, and specifically what happens when they hit zero.

A G2 reviewer described the free allowance being consumed "far faster than I expected" at about 15 days of research work, and then every scrape returning **HTTP 402 "Insufficient credits"** with no grace period, no throttling and no cheaper fallback mode. The vendor's reply in the same thread points to the fix: paid plans can switch on pay-as-you-go, which tops up automatically up to a limit you set.

The billing docs explain how that actually behaves. While pay-as-you-go is on, requests are not cut off exactly at zero; each plan carries an overage allowance so a burst keeps running while a top-up settles: **1,500 credits on Hobby, 30,000 on Standard, 150,000 on Growth and 600,000 on Scale**. Once the monthly limit and that allowance are both gone, requests return HTTP 402 until the next billing cycle. The allowance is headroom, not credits you keep. Leave pay-as-you-go off, and you hit the wall at exactly zero.

Three more things reviewers flagged that the plan table doesn't show:

- **The dashboard can disagree with itself.** One reviewer saw "Credits used – last 7 days" read 0 while the Usage page showed 883 credits consumed over two days.
- **No cost preview per request.** Multiple reviewers, on both G2 and AWS Marketplace, asked for an estimate before a job runs. This matters most when an agent decides on its own whether to search, scrape or extract.
- **Error pages still cost.** A page that responds with 403 or 404 is still returned to you and costs 1 credit. A scrape that returns no result at all is not charged.

And two commercial constraints worth knowing before you upgrade: unused credits do **not** carry into the next month on Free, Hobby, Standard or Growth. Scale carries one month; Enterprise is custom. There is also no lifetime or one-time purchase option, which one reviewer listed as a gap.

## What a credit actually buys

Credit costs vary by endpoint, which is why an agent's monthly bill is hard to guess in advance.

| Action | Credits | What 1,000 credits gets you |
| --- | --- | --- |
| Basic scrape or crawl | 1 per page | 1,000 pages |
| JSON, question or highlights format | 5 per page (1 + 4) | 200 pages |
| Search | 2 per 10 results, rounded up | 5,000 results |
| Map | 1 per call | 1,000 calls |
| Interact, code only | 2 per browser minute | 500 minutes |
| Interact with a prompt | 7 per browser minute | ~142 minutes |
| Monitor | 1 per page per check | 1,000 checks |
| Monitor, deterministic extraction | 7 per page per check | ~142 checks |
| Agent (preview) | 5 free runs per day, then dynamic | — |

Structured extraction is the line item that surprises people. Asking for JSON costs five times a page scrape, so a crawl of 4,000 pages that returns Markdown is 4,000 credits, while the same crawl with a JSON schema is 20,000. On a 100,000-credit Standard plan that is the difference between a comfortable month and an overage.

Search rounds up per ten results, so 11 results bill as 4 credits, and scraping those results adds per-page costs on top.

👉 [Compare the paid tiers if your free credits keep running out](https://firecrawl.link/frvps)

## Picking a plan by credits per dollar

The gap between Hobby and the higher tiers is the most useful number in this whole article.

| Plan | Monthly price | Credits | Credits per $1 | Annual vs 12 monthly payments |
| --- | --- | --- | --- | --- |
| Hobby | $19 | 5,000 | 263 | $190, saves $38 |
| Standard | $99 | 100,000 | 1,010 | $990, saves $198 |
| Growth | $399 | 500,000 | 1,253 | $3,990, saves $798 |
| Scale | $749 | 1,000,000 | 1,335 | $7,190, saves $1,798 |

Hobby's credit costs about **3.8 times** what Standard's does, and roughly five times Scale's. That isn't a pricing trick, it's a volume curve, but it means Hobby is a validation tier. Any team running daily crawls should be looking at Standard, where the same $99 buys 100,000 credits instead of 5,000.

Rough sizing by workload:

- A few hundred pages a month while you evaluate output quality: Free, then Hobby.
- Daily scraping of a few hundred to a few thousand pages, or around 2,500 searches a month: **Standard**. 100,000 credits covers 20,000 JSON pages or 50,000 plain Markdown pages.
- Whole-site archiving, multi-client agency work, scheduled CRM refresh: **Growth**, 500,000 credits.
- Continuous crawling, a need for 100 concurrent requests, invoice billing rather than card charges, or credit rollover: **Scale**.

Extra credits can be loaded manually on any paid plan, and you can set a monthly spend limit to cap exposure. If you set it to zero, automatic top-ups stop.

## Who shouldn't buy Firecrawl

**Anyone buying it for SEO keyword research.** A G2 reviewer working in SEO found the Agent endpoint weak for that job: no search-volume data, no long-tail or URL-slug discovery. Firecrawl gathers and cleans pages; it doesn't replace a keyword database.

**Anyone who wants a one-time purchase.** There is no lifetime deal and no buyout option.

**Anyone whose main targets are heavily protected sites.** Reviewers report that some strongly anti-bot-protected pages still fail or return thin content, requiring a manual retry or a different setting. If that's your entire use case, budget for the failure rate.

**Anyone who wants a finished, no-code research assistant.** This is an API with an MCP server and CLI. Teams that want a ready-made agent product will find the raw interface more work than they expected, and several reviewers said the growing number of tools and options takes time to learn.

If a different shape of tool fits better, these are the alternatives reviewers and directories compare it against, with prices as published in November 2026: **Browserbase** has a free tier and a Developer plan at $20/month, and its strength is hosted browsers that handle logins and forms, though you clean the content yourself. **Steel** is an open-source browser API at $0 plus usage, with a Scale plan at $250/month and fewer data features. **E2B** offers a free Hobby tier and a Pro plan at $150/month plus usage, but it's a sandbox for running agent code, not a web data service. **Browse AI** starts at $19/month billed annually for no-code bots, with site limits per plan.

## FAQ

**How long do the 1,000 free credits last?**
One G2 reviewer measured about 15 days of normal research work. It's entirely dependent on what you run: 1,000 plain page scrapes, 200 structured JSON pages, or 5,000 search results all cost the same 1,000 credits. A small two-person team reported the free tier delivers value every week.

**What happens if I run out mid-month?**
On the free plan, requests return HTTP 402 immediately. On a paid plan with pay-as-you-go enabled, you continue into an overage allowance (1,500, 30,000, 150,000 or 600,000 credits depending on tier) while a top-up settles, then hit 402 until the next cycle. With pay-as-you-go off, you stop at zero.

**Is there a free trial?**
No trial in the usual sense. There is a permanent free plan with 1,000 credits a month and no card required, which reviewers describe as enough to evaluate the product properly before paying.

**Do unused credits roll over?**
No on Free, Hobby, Standard and Growth. Scale carries credits for one month; Enterprise is custom.

**Is SOC 2 available on the cheap plans?**
SOC 2 Type II is listed on every plan, including Free. Zero data retention, SSO and SCIM are Enterprise only.

## The short version for each kind of buyer

Only validating an idea: stay on Free, learn the per-feature costs on 1,000 credits, then decide.

Running a few dozen to a few thousand pages a day: **Standard billed annually at $83/month**, which buys 100,000 credits and drops your per-credit cost by nearly 4x compared with Hobby. If you expect to write a lot of JSON schemas rather than plain Markdown, halve your effective page count before choosing.

Archiving entire sites or refreshing large datasets on a schedule: **Growth at $333/month billed annually**, or Scale if you need 100 concurrent requests, credit rollover, invoice billing and priority support.

Two things to confirm at checkout. First, whether you're signing up on monthly or annual billing, because the $16 versus $19 difference per month compounds across the year and the annual commitment is what produces the advertised rate. Second, whether you've turned pay-as-you-go on and set a monthly spend limit, since that setting is the only thing standing between a heavy crawl and a hard 402 in the middle of a run.

👉 [Pick a Firecrawl plan and start on the free tier](https://firecrawl.link/frvps)
