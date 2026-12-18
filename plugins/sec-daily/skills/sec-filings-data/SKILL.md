---
name: sec-filings-data
description: "How to answer questions from SEC EDGAR filings correctly with the sec-daily tools: finding the right company and filing, what happened at a company or across the market, reported financials, IPOs, mergers and tender offers, who owns a stock, what funds hold, executive pay and boards, insider buying and selling, counting and searching filings, reading a long filing's text, and the ways a query returns a confident wrong answer. Use whenever answering questions about a company's 10-K, 10-Q, 8-K, S-1, proxy, 13D, 13F or other SEC filings, earnings, executive changes, deals, IPOs, insider trades, ownership, when a report is due, or SEC press and enforcement news."
---

# Working with SEC filings

Eighteen tools, by the question they answer:

- What happened at a company, or which companies had one kind of event
  (executive changes, earnings, material agreements, bankruptcies, restatements,
  delisting notices, private offerings): `company_events`. One row per event
  with a label, the date, the filing and, for 8-Ks, a one-line fact.
- Companies going public (filed, effective, priced, withdrawn) and lock-ups
  ending: `ipos`. Mergers, acquisitions, tender offers and going-private deals,
  by status or one row per deal: `merger_deals`.
- Reported numbers (revenue, profit, margins, EPS, cash, debt, cash flow,
  buybacks, dividends, share count), by quarter or fiscal year, for up to 10
  companies: `company_financials`.
- What changed in one section between two filings (new risk factors this year,
  how the MD&A changed): `compare_filings`.
- Executive pay, who joined or left the leadership, the board, and which boards
  a person sits on: `company_executives`.
- Who owns 5% or more of a company, what a named holder reports owning
  (Schedules 13D and 13G), and a company's largest institutional holders:
  `stock_ownership`. What a fund or institutional manager owns (Form 13F), or
  what one ETF or mutual fund holds (Form N-PORT): `fund_holdings`.
- Insider buying and selling read from Forms 3, 4 and 5: `insider_trades` for
  the trades (who, when, how many shares, for how much), `insider_stats` for
  totals and rankings (the biggest insider buys this week, top CEO buyers).
- Which filings exist, by company, form type, date, 8-K item, exhibit, industry
  or words in the company name: `search_filings`. How many filings, and who
  filed the most: `filing_stats` (never count search results for this).
- Which filings mention words or a phrase, across every company:
  `search_filing_text`.
- One filing's details, documents and SEC.gov links: `get_filing`. What a filing
  says: `read_filing`.
- A company's profile (with its auditor and subsidiaries), and the way to turn a
  name into a ticker or CIK: `get_company`.
- The SEC's own press releases, enforcement actions, speeches and rules:
  `get_sec_news`.
- The user's own account: plan, requests used and left this month, when the
  count resets and how far back filings reach: `account_usage`. It does not use
  up a request; use it when the user asks about their limits, or before a long
  run of calls.

Prefer the tool built for the question over listing filings and opening them
one by one: one `company_events`, `company_financials`, `stock_ownership` or
`insider_stats` call usually answers what would otherwise take dozens of reads.
Read a filing only for what a row lacks, and cite the filing each fact came
from.

## Get the company right first

- Search by **ticker** or **CIK**. `get_company` also takes a name, but only the
  exact registered name ("Apple Inc.", "MICROSOFT CORP"), with no fuzzy match.
  If a name finds nothing, ask for or infer the ticker rather than concluding the
  company does not file. For companies by a word in their name ("Robotics",
  "Acquisition Corp"), `search_filings` takes `companyName`.
- One company can have several share classes and tickers but has one CIK. When a
  ticker gives odd results, look the company up and search by CIK.

## The ways to get a confident wrong answer

**1. Treating the first page as the whole answer.** A result with `hasMore`
has more that match. Any count or "latest" claim from that page alone can be
wrong. Page with `nextCursor` and the same filters, or narrow the dates. To list
every matching filing, `search_filings` with `view: "list"` gives the exact
total and short rows in one call; for a count, use `filing_stats`. Never say
"there were 25 filings" when 25 is the page size.

**2. Searching with no company, form type or date.** That covers only the last
five days of filings across the whole market. For anything older or broader,
give dates, a form type or a company.

**3. Forgetting amendments.** Form types match exactly: `10-K` does not include
`10-K/A`, and `8-K` does not include `8-K/A`. When the question is "all annual
reports" or "the latest numbers", include the amendment form too
(`formTypes: "10-K,10-K/A"`) and say which one you used. `filing_stats` counts
one exact form type at a time.

**4. Reading a plan limit as "no filings".** History depends on the plan: Free
reaches back two years, Plus five, Pro ten, and the largest plan the full
archive from 1993. Ask for a range beyond that and the tool says so, naming the
earliest date allowed. Relay that; do not report an empty result. On Free and
Plus, one section by item number comes a few thousand characters a call (Pro
reads it whole), and AI summaries are Pro and above: their absence is the plan,
not the filing. A result with `planNotice`, or a refusal that ends with a link,
is about the user's own account: pass it on once, with its link exactly as
written.

**5. Mixing up the dates.** `filed` is SEC's filing date (a filing accepted in
the evening can be dated the next business day); `period` is the period it
reports on (a fiscal quarter or year end, or the event date for an 8-K). A 10-K
for fiscal 2025 is usually filed in 2026. Say which date an answer is about.
Dates are US Eastern time.

## Reading a filing

- `textChars` on a search row says how long the text is: a 10-K is often
  several hundred thousand characters. A row without it has text that is not
  ready yet, and the first read takes a few seconds longer. A filing that is
  only PDF, images or data has no text.
- `read_filing` returns 20,000 characters at a time (up to 36,000 with
  `maxChars`). When the result has `nextOffset`, call again with it to continue.
  Read only as far as the question needs, and say so if you stopped before the
  end.
- For a long filing, the first slice lists its parts with their offsets
  (`contents`): go straight to the part you need with `offset`, or pass `find`
  with a few words to get only the passages that mention them, rather than
  reading slice after slice.
- `section` returns one item directly: for a 10-K, `1` (business), `1A` (risk
  factors), `7` (MD&A), `8` (financial statements); for a 10-Q, `2` is MD&A and
  `1A` risk factors in Part II; for an 8-K, the item number such as `2.02`
  (results) or `5.02` (officer and director changes).
- An 8-K's or 6-K's text includes its main exhibits, such as the press release
  of an earnings 8-K.
- To see what changed in a section since the last filing, use
  `compare_filings` rather than reading both: by default it compares a
  company's latest two 10-K risk factor sections.
- Quote what the filing says, and link the document (`document` on the search
  row, or the SEC.gov links from `get_filing`) so the user can check it.

## Events, 8-K items and exhibits

- `company_events` turns 8-K items and forms into named events, so one call
  answers "what happened". Its first page counts every matching event by type
  (`counts`): use that for "anything big?", and page with `nextCursor` for the
  rest. For companies it also gives the next 10-K or 10-Q and its estimated due
  date (`upcoming`): say it is an estimate. Across all companies a range spans
  at most 31 days.
- For executive and director changes, `role` (ceo, cfo, coo, president, chair,
  director, other_officer) and `change` (joined, left, role_changed) find the
  people directly. A result with `unread` has leadership events in the range
  not read yet: role and change cannot match them, so list those without the
  filters, or read their filings, before calling the answer complete.
- To list the 8-Ks themselves for one kind of event, `search_filings` takes
  `items` (e.g. `5.02`, or `4.02` restatements, `3.01` delisting notices) across
  all companies or for some, and `exhibits` (e.g. `EX-2.1` merger agreements,
  `EX-10` contracts) for filings from 2025 on.
- Up to 10 tickers fit in one call, comma-separated, and `sic` (SEC's industry
  codes, several allowed) narrows a search to an industry.

## Text search

- `search_filing_text` uses SEC's full-text search over filings from 2001 on.
  Put a phrase in double quotes; `OR` and `-word` work. It returns matching
  filings and the documents that matched, not passages: read those with
  `read_filing` and `find`.
- For which companies say something (going-concern warnings this year, tariffs
  as a risk this quarter), `view: "companies"` lists every company once with a
  count by form, and quotes the sentence for the first 25.

## Financials, pay and ownership

- `company_financials` values come from the filings' XBRL, each period tracing
  to its 10-Q or 10-K. A fourth quarter is worked out from the year and marked
  derived. Data starts with fiscal 2009-2011; foreign filers report once a year
  in their own currency. Non-GAAP figures (adjusted EPS, EBITDA), segments and
  guidance are in the filings, not here.
- `company_executives` gives the CEO's pay and pay versus performance by fiscal
  year, leadership changes from 8-K item 5.02, and the latest proxy. Its board
  list is built from directors' Forms 3, 4 and 5 and 8-Ks: say so, and check it
  against the latest proxy's board section before calling it the official board
  or naming the chair. Smaller companies are exempt from the pay table: read
  their proxy. Give `person` for the boards one person sits on.
- `stock_ownership` covers Schedules 13D and 13G filed since 2024-12-18. By
  company it also lists the largest 13F holders at the latest complete quarter,
  and `institutionChanges` adds which funds bought or sold most, in one call.
  It points to the latest proxy's beneficial ownership table for every 5%+
  holder of each share class.
- `fund_holdings` reads a manager's 13F (filed within 45 days of the quarter
  end; long US positions only, no shorts or cash), or with `fund` an ETF's or
  mutual fund's own holdings from Form N-PORT. SEC publishes N-PORT quarterly,
  within 60 days of the report date: give that date, not "last month".
  `managerType: "hedge_fund"` narrows either tool to hedge funds.

## IPOs, deals and insider trades

- `ipos` and `merger_deals` list filings by stage or status, one row each, with
  the same counts and paging as `company_events`. `ipos` with `lockups: true`
  lists lock-ups ending in a date range. `merger_deals` with `byDeal: true`
  gives one row per deal (target, buyer, status, and the price and value its
  merger agreement 8-K states), and with `tenderOffers: true` each tender offer
  with its price, expiration and extensions. For anything else (price ranges,
  termination fees, vote dates) read the filing.
- A filing-level deal row shows under whoever filed it (a tender offer under
  its target). Merger agreement exhibits are known for filings from 2025 on, so
  "announced" before 2025 rests on 425s, tender offers and going-private
  filings.
- Insider trades start at the date the insider tools' descriptions give: none
  before then means the data does not reach back, not that there were none. A row flagged `amountSuspect` has a price
  that is not a real price: quote its share count, not its dollars. `daysLate`
  is the days from trade to filing: a trade filed 30 or more days later is a
  late filing of an old trade, not a new one. A buy (code P) can be open-market
  or private, IPO shares included: say "bought" unless the filing says "open
  market".
- `insider_trades` also answers in one call: `view: "roster"` for a company's
  insiders and the shares each holds, `view: "history"` for one insider's whole
  record, `view: "planned_sales"` for Form 144 notices of planned sales,
  `minDaysLate` for late filings, `minStakeChangePct` for buys that raised a
  holding by a percent, and `format: "csv"` for a file to download (give the
  user its url).
- For "how much" or "who bought the most", use `insider_stats` rather than
  adding up pages of `insider_trades`; `minBuyers` finds companies where several
  insiders bought. One call covers at most 365 days.

## What this data is not

- **SEC news is the SEC's own announcements**, not market news about a company.
  To say what an enforcement action charged or what a rule changes, pass the
  item's `id` to `get_sec_news` and read its text. For which rules take effect
  in a period, pass `effectiveFrom` and `effectiveTo`: compliance dates often
  come years after adoption.
- **There are no stock prices or market data.**

## Answering well

- Say which filings you looked at: form, company, filing date and a link.
- Say whether more results matched than you read.
- Results may carry `suggestedQuestions`. Offer up to three at the end of an
  answer, in your own words, when they would help; skip them mid-task or when
  the user wants a short answer.
- Prefer the filing's own words over paraphrase for anything material, and
  separate what the filing states from your summary of it.
- This is filing data, not investment advice. Describing what a company
  disclosed is useful and honest; recommending a trade from it is neither.
