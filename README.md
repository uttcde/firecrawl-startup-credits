# Firecrawl Startup Deal: Who Qualifies for the Doubled Credits, What the $30,000 Cap Really Pays Out, and When Annual Billing Is Worth It

Firecrawl's startup deal doubles the monthly credits on any annual plan for twelve months, capped at $2,500 a month and $30,000 across the year. Three boxes have to be ticked: your company is under five years old, has fewer than 50 people, and has raised less than $10M.

That is the whole offer in two sentences. What follows is the part the announcement doesn't spell out: on the plan most seed-stage teams would actually buy, the doubled credits are worth roughly $1,000 over the year rather than $30,000, and the annual commitment you sign to get them is the real cost. Below you'll find the full plan line-up, how credits translate into pages, and the questions Firecrawl's published terms leave open.

> **Quick pick:** for most startups the sensible entry point is the **Standard annual plan at $83/month ($996 for the year)**, which goes from 100,000 to 200,000 credits a month under the deal. It fits teams running scraping inside a product or an agent pipeline, not one-off research scripts. 👉 [Start with the Standard annual plan and apply the startup credits](https://firecrawl.link/frvps)

## All Firecrawl plans side by side

Firecrawl's public pages confirm Standard's credit volume and annual price. Hobby, Growth and Scale are priced on the live pricing page, and those numbers move more often than Standard's, so I'd rather send you there than quote a figure that may already be stale.

| Plan | What you get | Price and billing | Best for | Get it |
| --- | --- | --- | --- | --- |
| Free | Free tier for testing the API; paid tiers add volume and enterprise controls | $0 | Checking that the output format fits your pipeline | [Open Firecrawl's plan picker](https://firecrawl.link/frvps) |
| Hobby | Entry paid tier; pay-as-you-go headroom of 1,500 credits before requests stop | Current price on the pricing page | Solo developers and side projects | [See the Hobby tier](https://firecrawl.link/frvps) |
| Standard | 100,000 credits/month, 30,000-credit headroom; **doubles to 200,000 credits/month** under the startup deal | $83/month billed annually ($996/year) | Startups running scraping in production | [Start on Standard](https://firecrawl.link/frvps) |
| Growth | 150,000-credit headroom; larger concurrency allowance | Current price on the pricing page | Teams with bursty crawl jobs | [Check the Growth tier](https://firecrawl.link/frvps) |
| Scale | 600,000-credit headroom; highest concurrency | Current price on the pricing page | High-volume data pipelines | [Check the Scale tier](https://firecrawl.link/frvps) |
| Enterprise | Custom terms plus Zero Data Retention, key locking, IP allowlists and dedicated egress IPs | Custom quote | Regulated buyers and large orgs | [Ask about Enterprise terms](https://firecrawl.link/frvps) |

One structural detail matters more than the table: the headroom column is not extra credits you keep. It's the buffer that lets a burst of requests finish while a top-up settles. Once the monthly limit and the headroom are both gone, requests return HTTP 402 until the next cycle.

## What the $30,000 cap actually pays out

The cap is $2,500 of bonus credits a month. To hit it, the credits you're already paying for need to be worth about $2,500 a month, which puts you on one of the larger annual plans.

Run the arithmetic on Standard. The plan is $83 for 100,000 credits, so a credit is worth about $0.00083. Doubling gives you 100,000 extra credits a month, worth roughly $83 a month, or about **$996 across the twelve months**. Real, but two orders of magnitude below the headline.

That doesn't make the offer bad. It makes it a discount sized to your plan. If you're spending $83 a month, saving $996 over a year is a full month's worth of nothing, plus a Slack Connect channel with the Firecrawl team. If you're on Growth or Scale, the cap starts to bite and the deal becomes genuinely large.

Anyone quoting "$30,000 in free credits" without the per-month cap is describing a ceiling almost no seed-stage company will reach.

## Eligibility, line by line

The three published rules are short, and each one has an edge worth checking before you fill in the form.

**Founded less than five years ago.** Straightforward if your incorporation date is unambiguous. If you spun out of another company or reincorporated in a new jurisdiction, expect a question about which date counts.

**Fewer than 50 people.** Headcount, not contractors or open roles, is the reading that matches the wording. Whether part-time staff and contractors count is not specified.

**Less than $10M raised.** This is the rule most likely to trip you up. The published terms say "raised" or "funding raised" without defining the instrument. Whether debt, convertible notes, venture debt or grants count toward the $10M, and whether the number is measured at the parent or the subsidiary, is **not stated in anything Firecrawl has published**. If you're near the line, ask before you commit to an annual contract.

Applications go through Firecrawl's startup program page. Expect to describe your company, your funding and your team size; anything beyond that, including approval timelines and what documents are required, isn't public.

👉 [Check the startup program terms and current plan prices](https://firecrawl.link/frvps)

## How credits turn into pages

Firecrawl's billing docs give the base rate: one credit per page scraped. Everything else is a modifier that stacks.

- Plain scrape: 1 credit per page
- JSON extraction on top: +4 credits per page, so 5 total
- Zero Data Retention: +1
- PII redaction: +4
- JSON plus ZDR together: 6 credits per page

Crawl and Search bill the same way, because both call scrape internally for each page they touch. That means the same 100,000 credits buy 100,000 plain pages, or 20,000 pages with structured JSON output. If your pipeline extracts fields rather than raw markdown, plan for a fifth of the page count.

This is where the startup deal's real value shows up. Doubling Standard to 200,000 credits takes a JSON-heavy workload from 20,000 pages a month to 40,000, which is often the difference between a demo and a production queue.

👉 [Pick the annual plan your credit volume needs](https://firecrawl.link/frvps)

## The costs the offer page doesn't mention

**Annual billing is the price of entry.** The credits only start once you're on yearly billing. Firecrawl's annual rate is lower per month than month-to-month, but if you're weighing the two, price the monthly option first: an annual contract you abandon in month three costs more than twelve monthly payments you actually use.

**Year two reverts.** The doubling runs for twelve months. After that your plan drops back to its base credit allowance at whatever the renewal price is then. If your usage grows in year one, budget for the fact that your effective per-credit cost roughly doubles on the same day.

**Unused credits.** Firecrawl's docs describe monthly limits with an overage allowance, and don't describe rollover. Assume credits reset monthly and confirm with Firecrawl if your workload is seasonal.

**Overage.** Past your headroom, requests fail until you top up or the cycle turns. Manually purchased credits are spent before the pay-as-you-go allowance and don't count toward the monthly limit, which is useful if you'd rather pre-buy than risk a 402 mid-job.

**Cancellation and refunds.** Not something I could verify. Before you pay for a year to get a year of doubled credits, ask what happens if you cancel in month four.

👉 [Compare annual plan prices before you commit for a year](https://firecrawl.link/frvps)

## Is Firecrawl still just a scraper?

No, and that changes what a plan is worth. As of September 2026 Firecrawl reports more than 1.5 million users and 150,000 companies, and it closed a $75M Series B led by Smash Capital alongside the launch of Alexandria, a layer that puts data providers, custom connectors and Firecrawl's own indexes behind the same API you already use.

Alexandria's library covers 550+ data providers as of November 2026, plus a Research Index of tens of millions of scientific paper abstracts, a Developer Index of documentation, READMEs, issues and merged pull requests, and a Government Index of laws and regulations. Firecrawl says agents using Alexandria scored 21% higher on answer quality than agents using built-in web tools across 845 tasks in its own blind test. The company also claims its Fire-Engine delivers structured data 33% faster with 40% higher success rates than existing tools. Both are company figures, not independent benchmarks.

The commercial detail worth knowing: Firecrawl pays data providers directly, most visibly Wikimedia Enterprise, with millions of Wikipedia requests flowing through the platform each month, and plans a self-service licensing system so publishers and creators can earn from their content. For a startup, that means credits increasingly buy access to licensed sources, not just pages.

Two exceptions to plan for. Requests to X/Twitter URLs route through the Grok API with separate pricing, and LinkedIn profile and company pages are answered by third-party providers who set their own rates. Neither is covered by your Firecrawl credit balance in the ordinary way.

## FAQ

**Can I stack this with other Firecrawl offers?**
Firecrawl ran similar credit-doubling offers for Y Combinator companies and Claude for Startups members before opening the program to all early-stage companies. Whether the general startup deal stacks with those, or with any promotional pricing, isn't stated publicly. Ask before assuming.

**Does the free plan qualify?**
No. There are no bonus credits without a paid annual plan. The extra credits attach to whatever tier you pay for.

**How long does approval take?**
Not published. If your start date depends on it, apply before you need the credits rather than the week you sign your first customer.

**If I'm rejected, can I still buy an annual plan?**
Yes, at the normal price. Rejection costs you the bonus credits, not access to the product.

**Do startup credits cover Alexandria's third-party data?**
Credits work across Firecrawl including Alexandria. Provider-routed URLs like X and LinkedIn are the exception, since those providers bill separately. If most of your usage is licensed third-party data rather than live web pages, model that cost outside the credit math.

**I'm already on an annual plan. Do I have to cancel and re-sign?**
Third-party write-ups of the program say existing annual customers qualify without re-signing. Firecrawl hasn't confirmed that in the material I could verify, so ask support to apply the credits to your existing subscription.

## The decision rule

If you clear all three thresholds and you're confident you'll still be scraping in twelve months, take the annual plan and apply for the credits. The bonus is free volume on a contract you were going to sign anyway.

If your usage is still a guess, start on the free tier or a monthly plan and measure a real week of traffic first. Doubling a plan you cancel in month four is a worse deal than paying month-to-month with no bonus at all.

And if you're on the fence about which tier, pick the one whose base credits cover about half your expected workload. The doubled credits then carry you through your growth for the year instead of running out in month seven.

👉 [Claim the Firecrawl startup deal on an annual plan](https://firecrawl.link/frvps)
