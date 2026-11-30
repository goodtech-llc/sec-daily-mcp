# SEC Daily

Ask Claude about SEC filings from US public companies — annual and quarterly
reports, 8-K announcements, registration statements, proxy statements and every
other form on EDGAR — via the [SEC Daily API](https://www.secdailyapi.com).

The plugin adds eighteen tools and a skill:

- **What happened at companies**: executive and director changes, earnings,
  material agreements, bankruptcies, restatements, annual reports, 5%+ stakes,
  private offerings and more, as events read from the filings, with who joined
  or left in which role. For up to 10 companies (a watchlist digest) or across
  the market, plus each company's next 10-K or 10-Q due date.
- **IPOs**: companies that filed to go public, were declared effective, priced
  or withdrew, from the market or for one company's IPO timeline, and IPO
  lock-ups ending in a date range.
- **Mergers and acquisitions**: deals announced (merger agreements, deal
  communications, tender offers, going private), pending (merger registrations
  and proxies) and completed; one row per deal with its target, buyer and
  price; and tender offers with their price, expiration and extensions.
- **Company financials**: revenue, profit, margins, EPS, cash, debt, cash flow,
  buybacks, dividends and share count by quarter or fiscal year, for up to 10
  companies, each value traced to its 10-Q or 10-K.
- **Compare two filings**: what changed in one section, such as this year's
  new risk factors against last year's.
- **Executive pay and leadership**: the CEO's pay and pay versus performance by
  year, who joined or left, the board, and which boards a person sits on.
- **Who owns a stock**: 5%+ holders from Schedules 13D and 13G (activists,
  large holders), what a named holder owns, new stakes across the market, and a
  company's largest institutional holders and which funds bought or sold it.
- **What a fund owns**: a manager's 13F portfolio and what it bought and sold,
  or an ETF's or mutual fund's holdings from Form N-PORT.
- **Insider trades**: who bought or sold shares, when, how many and for how
  much, from Forms 3, 4 and 5, plus a company's insider roster, one insider's
  record, Form 144 planned sales and CSV export; and **insider totals and
  rankings**, such as the biggest insider buys this week or the top CEO buyers.
- **Search filings** by company (ticker or CIK, up to 10 at once), industry,
  words in the company name, form type, filing date, 8-K item and exhibit type.
- **Search filing text**: which filings, or which companies, mention a word or
  phrase, across every company from 2001 on.
- **Count filings**: how many were filed, and which companies or form types
  filed the most.
- **Get a filing**: the company, dates, 8-K items, its documents with SEC.gov
  links, and an AI summary on Pro and above.
- **Read a filing's text** a slice at a time, find the passages that mention
  a few words, or read one section by item number, such as a 10-K's risk
  factors (whole on Pro, a few thousand characters a call on Free and Plus).
- **Look up a company**: CIK, ticker, exchange, industry, fiscal year end,
  former names, auditor and subsidiaries.
- **SEC news**: press releases, speeches, litigation releases, administrative
  proceedings, trading suspensions and rules (with when they take effect), with
  each item's full text.
- **Account usage**: your plan, requests used and left this month, and when the
  count resets. Checking does not use up a request.
- **A skill** that teaches Claude how this data behaves: paging through results
  instead of reporting the first page as a total, filing date versus period of
  report, why an unfiltered search covers only a few days, and which limits come
  from your plan rather than from the data.

## Setup

In Claude Code:

```shell
/plugin install sec-daily --marketplace goodtech-llc/sec-daily-mcp
```

Nothing to configure. The first time Claude uses a tool, it asks you to sign in
to SEC Daily (the same account as the website; creating one takes a minute). If
you don't have an API key yet, one is created for you on your plan, free unless
you've upgraded.

In Claude Code, if the sign-in window does not open by itself, run `/mcp`,
choose the SEC Daily server and pick **Authenticate**. In Cowork and the Claude
apps, connect it from the plugin's **Connectors** tab.

Requests go to the hosted server at `https://api.secdailyapi.com/mcp` and count
toward your plan. Nothing runs locally.

**Prefer an API key?** Add the server yourself instead of using the plugin:
`claude mcp add --transport http sec-daily https://api.secdailyapi.com/mcp --header "x-api-key: YOUR_KEY"`
(keys at your [dashboard](https://www.secdailyapi.com/dashboard)).

## Things to ask

- "What did Nvidia say about risks in its latest 10-K?"
- "List Tesla's 8-K filings from the last three months and what each was about."
- "Summarize Apple's most recent 10-Q."
- "What enforcement actions did the SEC announce this month?"
- "Which IPOs priced this week, and at what price?"
- "Which companies had the biggest insider buys this month?"
- "How have Microsoft's revenue and margins changed over the last eight quarters?"
- "What new risk factors did Apple add in its latest 10-K?"
- "Who owns more than 5% of Palantir, and which funds bought it last quarter?"

## Notes

This is filing data, not investment advice. The free plan reaches back two
years, Plus five, Pro ten, and the largest plan the full archive from 1993.
Insider trades start in 2025.

Support: support@secdailyapi.com · [Documentation](https://www.secdailyapi.com/docs) ·
License: Apache-2.0
