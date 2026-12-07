# Firecrawl vs Jina AI: Per-Page Credits or Per-Token Billing? What 100K Pages Actually Costs, Where the Licensing Trap Is, and Which One Your Pipeline Needs (Full Plan Table)

Reading one URL at a time, Jina Reader is the cheaper tool. A $50 pack buys 1 billion tokens at $0.050 per 1M, and a normal-length page costs a fraction of a cent. Crawling a site, running search, or asking for structured JSON on every page is Firecrawl's territory: Hobby is $19/month for 5,000 credits, or $16/month billed annually, and one credit buys one scraped page.

The billing units are where most comparisons go wrong. Jina meters output tokens, so your cost per page moves with article length. Firecrawl meters pages, so your cost stays flat until you switch on an extraction format that costs extra credits. Everything below works through the plans, the per-page math, the license terms, and the benchmark numbers so you can pick without guessing.

> **Quick pick:** building a RAG or agent pipeline that touches more than a handful of URLs? Start on Firecrawl Hobby at $19/month ($16/month annual) with 5,000 credits, and move to Standard at $99/month ($83 annual) once you pass 5,000 pages a month. If every page needs JSON extraction, plan for Growth at $399/month ($333 annual) at the 100K-page mark.
>
> 👉 [See the Hobby plan and what a credit covers](https://firecrawl.link/frvps)

## Every Firecrawl plan, with the numbers that change the bill

Firecrawl sells one credit balance shared across scrape, crawl, map, search, and interact. One credit is one page on a basic scrape or crawl, one credit is one map call, search costs 2 credits per 10 results, and Interact runs 2 credits per browser minute. Formats are where budgets break: JSON, question, and highlights each add 4 credits per page, and every PDF page adds 1 credit on top of the base page cost.

| Plan | Credits / month | Monthly | Annual (per month) | What's worth knowing | Get started |
| --- | --- | --- | --- | --- | --- |
| Free | 1,000 | $0 | $0 | No card; 2 concurrent browsers; scrape from 10 requests/min | [Start free](https://firecrawl.link/frvps) |
| Hobby | 5,000 | $19 | $16 | 5 concurrent browsers; around 100 scrape requests/min, 20 crawl submissions/min | [Open Hobby](https://firecrawl.link/frvps) |
| Standard | 100,000 | $99 | $83 | 100K pages, or roughly 50K searches at 10 results each | [Open Standard](https://firecrawl.link/frvps) |
| Growth | 500,000 | $399 | $333 | The tier that absorbs JSON extraction at 100K pages | [Open Growth](https://firecrawl.link/frvps) |
| Scale | 1,000,000 | $749 | $599 | One month of credit rollover; invoice billing against a signed order form | [Open Scale](https://firecrawl.link/frvps) |
| Enterprise | Custom | Custom | Custom | Custom credits and concurrency, zero data retention, custom SLA | [Talk to sales](https://firecrawl.link/frvps) |

Rate ceilings climb with the plan: scrape goes from 10 requests per minute on Free to 10,000 on Scale, and crawl submissions from 2 to 2,000. Hobby and above can also load extra credits manually or set a monthly spend cap, which matters if you'd rather top up than jump a tier.

## What actually differs between Firecrawl and Jina AI

Scope, first. Jina Reader takes one URL and returns clean text, with a search endpoint alongside it that returns page content rather than links. Firecrawl exposes eight endpoints under one key: scrape, crawl, map, search, agent, interact, parse, and monitor. If your pipeline needs to walk a documentation site or a competitor's product catalog, Jina gives you a reader and leaves the queueing, politeness, and link discovery to you. Firecrawl's crawl endpoint does that in one call.

Output formats are the second split. Firecrawl returns markdown by default, plus HTML, raw HTML, links, images, screenshots, and change tracking. Structured JSON comes from a schema or prompt and adds 4 credits per page, so a 100K-page job with JSON extraction consumes 500K credits rather than 100K. That single multiplier moves you from Standard to Growth.

Search bills on different axes. Firecrawl charges 2 credits per 10 results, so Hobby's 5,000 credits buy about 2,500 searches. Jina's search endpoint consumes a fixed token count starting at 10,000 tokens per request, which works out to roughly $0.50 per 1,000 searches at the $50 pack rate. Cheap per search, but the cost scales with request count, not result count.

Caching differs too, and it affects real throughput. Firecrawl's `maxAge` defaults to 2 days and the company claims up to 5× speedups from cache hits. Jina returns a cached copy of the same URL for 5 minutes.

## The real cost of 100K pages, three ways

**Scenario one: 100K plain markdown pages a month.** Firecrawl: 100K credits, which is Standard at $99/month or $83/month on annual billing. Jina: modeled at $0.05–$0.40 per 1,000 pages, so $5 to $40 for the same volume, well inside a $50 pack. On raw token arithmetic Jina wins this one comfortably, provided your pages are ordinary length and you don't need crawl orchestration.

**Scenario two: 100K pages with JSON extraction.** Firecrawl: 5 credits per page, 500K credits, Growth at $399/month or $333/month annual. This is the case where the cheap-looking alternative stops being cheap in engineering time, because Jina has no equivalent schema-extraction endpoint and you'd be running an LLM over every page yourself, paying that model bill separately.

**Scenario three: a light month, around 10K pages.** Firecrawl: 10K credits, more than Hobby's 5,000, so either Standard at $99 or Hobby plus purchased top-ups. Jina: modeled consumption of $0.50 to $4, against a minimum pack of $50. The pack is a one-time purchase with no monthly subscription, and the terms make purchased credits non-refundable and non-exchangeable. Balance can roll into the next service period unless your order form says otherwise, so a quiet month isn't wasted, but you are still committing $50 before your first request.

That's the honest shape of it: Jina has the lower per-page price and the higher entry cost for small users; Firecrawl has the predictable per-page price and the lower entry cost, with surcharges that can triple your credit burn.

Two billing details that catch people. A page that responds with a 403 or 404 is still returned to you and still costs 1 credit, though a scrape that returns no result at all isn't charged. And Firecrawl's monthly credits reset each period on Free through Growth; only Scale gets one month of rollover, with the billing docs limiting rollover to annual Scale and Enterprise, so confirm before relying on it with monthly billing.

👉 [Compare Standard and Growth side by side](https://firecrawl.link/frvps)

## Open source is not the same as commercially usable

Firecrawl's core is AGPL-3.0, its SDKs are MIT, its official MCP server is MIT, and the repository has passed 200K GitHub stars. You can self-host the scrape, crawl, map, and search APIs with Docker Compose, which is the reason a lot of teams shortlist it for air-gapped or data-residency-sensitive work. Agent, browser, and the managed dashboards stay cloud-only. On the managed side the company holds SOC 2 Type II and offers GDPR compliance with a DPA, plus zero data retention on Enterprise.

Jina's Reader repository is Apache-2.0, and that's the line most comparison articles stop at. The models behind Reader are licensed CC-BY-NC 4.0, and Jina's own FAQ states this is not an open-source license. Commercial production use of the model requires a paid license, which Elastic has sold separately since 10 August 2026, alongside a commercial on-prem container license quoted per deal. Elastic acquired Jina in October 2025, so that commercial channel runs through Elastic Sales.

If you plan to fork the reader, fine. If you plan to run its weights in a product you charge for, budget for a license negotiation.

👉 [Check Firecrawl's plans and self-hosting options](https://firecrawl.link/frvps)

## What the 96% coverage number does and doesn't tell you

Firecrawl ran a benchmark on 13 January 2026 across 1,000 URLs drawn from news, documentation, e-commerce, and finance domains, scoring a page as a success if the tool retrieved at least 10% of the expected content. Results: 96% coverage, extraction F1 of 0.638, content recall of 0.639, and P95 latency of 3,387 ms. The dataset is public on HuggingFace as `firecrawl/scrape-content-dataset-v1`.

Treat it as a vendor benchmark. The page calls the test internally conducted in one place and independent in another, no third party has published a reproduction, and at least one comparison site declines to use the ranking for exactly that reason. The F1 of 0.638 is the more interesting figure: even the winning tool loses a meaningful share of page content, which is normal for boilerplate stripping and worth remembering before you trust any extractor with a compliance-sensitive page.

Firecrawl also states that Jina Reader averages 7.9 seconds per request. That number comes from the vendor, not from an independent test, and latency depends heavily on the page and the rendering path.

Throughput is a separate constraint worth checking against your own volume. One million pages a month averages about 23 requests per minute. That sits just above Jina's keyless 20 RPM ceiling and far below the 500 RPM a keyed account gets, so at that volume Jina needs a key regardless of price.

## When Jina Reader is the better call

Three cases, honestly.

You read single URLs on demand, inside an agent loop or a user-triggered fetch, and you never need to discover links yourself. A reader endpoint is the whole job, and Firecrawl's crawl and map endpoints are overhead you won't use.

Your pages are short. Jina's per-token billing means a page of a few hundred tokens costs almost nothing, while Firecrawl charges the same credit for a stub page as for a long article.

You want to try before paying. Keyless reads at 20 requests per minute need no account at all, which is a lower-friction start than any credit-based plan. The 10 million free tokens on a new key are a one-time grant, not a monthly refill, and they're labeled non-commercial, so they're for evaluation rather than production.

## FAQ

**Can I run production on the free tiers?**
Firecrawl's free plan gives 1,000 credits every month, refreshed monthly, no card, with 2 concurrent browsers and a 10 requests-per-minute scrape ceiling. Fine for a prototype, tight for anything else. Jina's free 10M tokens are a one-time grant under CC-BY-NC, so they don't renew and they don't cover commercial use.

**Do failed requests cost credits on Firecrawl?**
A scrape that returns no result isn't charged. A page that responds with an error status such as 403 or 404 is returned and costs 1 credit. Bulk crawls of dead link-heavy sites can burn credits on pages you'll throw away.

**Do unused credits roll over?**
Free, Hobby, Standard, and Growth credits reset monthly. Scale includes one month of rollover, Enterprise is custom, and extra credits you purchase stay until you cancel. The billing docs scope rollover to annual Scale and Enterprise, so verify your specific terms before you bank on it.

**Is JSON extraction really 5× the credit cost?**
It's 1 credit for the page plus 4 for the format, so yes, 5 credits per page. Question, highlights, audio transcription, video transcription, and PII redaction carry the same +4. Prompt-injection checks add 4, and zero data retention adds 1.

**Does search cost extra on top of scraping?**
Search draws from the same balance at 2 credits per 10 results. It returns page content alongside results, so a search that replaces a scrape can be cheaper than scraping each result separately.

## Which one to buy

Read a URL now and then, with short pages and no crawl logic: Jina Reader, bought as a $50 pack, accepting that the balance is non-refundable and the free tokens don't cover commercial work.

Need whole-site crawling, scheduled search, or structured output under one key: Firecrawl. Hobby at $19/month ($16 annual) covers prototypes and small crawls at 5,000 credits. Standard at $99/month ($83 annual) is the workhorse for 100K pages.

Running JSON extraction at 100K pages or more: skip straight to Growth at $399/month ($333 annual), because 500K credits is what that workload actually consumes.

Before you check out, confirm three things against your own workload: whether you're on monthly billing and therefore resetting credits each period, how many of your pages are PDFs or need JSON (each adds credits), and how much of your crawl will hit 403s and 404s that still bill. Those three variables decide whether you land on Hobby or double it.

Firecrawl's September 2026 $75M Series B is a reasonable signal that the crawl and agent endpoints keep getting investment, but it shouldn't drive your purchase. Your page count should.

👉 [Pick the Firecrawl plan that matches your monthly page volume](https://firecrawl.link/frvps)
