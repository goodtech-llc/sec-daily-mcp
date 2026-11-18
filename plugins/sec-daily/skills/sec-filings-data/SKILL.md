---
name: sec-filings-data
description: "How to answer questions from SEC EDGAR filings correctly with the sec-daily tools: finding the right company and filing, what happened at a company or across the market, IPOs, mergers and tender offers, insider buying and selling, counting filings, paging, reading a long filing's text, and the ways a query returns a confident wrong answer. Use whenever answering questions about a company's 10-K, 10-Q, 8-K, S-1, proxy or other SEC filings, executive changes, earnings, deals, IPOs, insider trades or other corporate events, when a report is due, or SEC press and enforcement news."
---

# Working with SEC filings

Eleven tools:

- `company_events`: what happened, according to the filings. One row per event
  (an executive change, earnings, a material agreement, a bankruptcy, an annual
  report, a 5%+ stake ...), with a label, the date, the filing and, for 8-Ks, a
  one-line fact. For up to 10 companies, or for event types across the market.
- `ipos`: the IPO pipeline by stage: filed (S-1, F-1), effective, priced
  (424B4), withdrawn. Only companies going public, SPACs included.
- `merger_deals`: mergers, acquisitions and tender offers by status: announced,
  pending, completed.
- `insider_trades`: insider buys and sells read from Forms 3, 4 and 5: who,
  when, how many shares and for how much.
- `insider_stats`: insider buying and selling added up: totals, a series, or
  the companies or insiders that bought or sold the most.
- `search_filings`: which filings exist. One row per filing, newest first.
- `filing_stats`: how many filings, and which companies or form types filed the
  most.
- `get_filing`: one filing's details, documents and links (and an AI summary on
  larger plans).
- `read_filing`: a filing's text, a slice at a time.
- `get_company`: a company's profile, and the way to turn a name into a ticker
  or CIK.
- `get_sec_news`: the SEC's own press releases, enforcement and rule news, and
  each release's full text.

Pick by the question:

- "What's new with NVDA?", "what has happened at X since August?", a digest for
  a watchlist, "which companies changed their CFO this week?" -> `company_events`.
- "Which IPOs priced this week?", "where is X in its IPO?" -> `ipos`.
- "Which deals were announced this month?", "is the X merger still pending?" ->
  `merger_deals`. Read the filing for price, terms or the vote date.
- "Did the CEO buy shares?", "insider sales at TSLA this quarter" ->
  `insider_trades`; "biggest insider buys this week", "top CEO buyers" ->
  `insider_stats`.
- "Show me Apple's 10-Ks", "8-Ks with a merger agreement this month" ->
  `search_filings`.
- "How many 8-Ks were filed last month?", "who filed the most 13Ds?" ->
  `filing_stats`. Never count search results for this.
- What a filing says -> `read_filing` on the one that answers it.

## Get the company right first

- Search by **ticker** or **CIK**. `get_company` also takes a name, but only the
  exact registered name ("Apple Inc.", "MICROSOFT CORP"), with no fuzzy match.
  If a name finds nothing, ask for or infer the ticker rather than concluding the
  company does not file.
- One company can have several share classes and tickers but has one CIK. When a
  ticker gives odd results, look the company up and search by CIK.

## The ways to get a confident wrong answer

**1. Treating the first page as the whole answer.** A result with `hasMore`
has more filings that match. Any count or "latest" claim from that page alone
can be wrong. Page with `nextCursor` and the same filters, or narrow the dates.
Never say "there were 25 filings" when 25 is the page size.

**2. Searching with no company, form type or date.** That covers only the last
five days of filings across the whole market. For anything older or broader,
give dates, a form type or a company.

**3. Forgetting amendments.** Form types match exactly: `10-K` does not include
`10-K/A`, and `8-K` does not include `8-K/A`. When the question is "all annual
reports" or "the latest numbers", include the amendment form too
(`formTypes: "10-K,10-K/A"`) and say which one you used.

**4. Reading a plan limit as "no filings".** History depends on the plan: Free
reaches back two years, Plus five, Pro ten, and the largest plan the full
archive from 1993. Ask for a range beyond that and the tool says so, naming the
earliest date allowed. Relay that; do not report an empty result. Reading one
section by item number needs a paid plan, and AI summaries are on larger plans:
their absence is the plan, not the filing.

**5. Mixing up the dates.** `filed` is when the filing reached EDGAR; `period`
is the period it reports on (a fiscal quarter or year end, or the event date
for an 8-K). A 10-K for fiscal 2025 is usually filed in 2026. Say which date an
answer is about. Dates are US Eastern time.

## Reading a filing

- Check `textChars` from `search_filings` or `get_filing` before reading: a
  10-K's text is often several hundred thousand characters.
- `read_filing` returns 20,000 characters at a time. When the result has
  `nextOffset`, call again with it to continue. Read only as far as the question
  needs, and say so if you stopped before the end.
- On paid plans, `section` returns one item directly: for a 10-K, `1`
  (business), `1A` (risk factors), `7` (MD&A), `8` (financial statements); for a
  10-Q, `2` is MD&A and `1A` risk factors in Part II; for an 8-K, the item
  number such as `2.02` (results) or `5.02` (officer and director changes).
- For a long filing, the first slice lists its parts with their offsets
  (`contents`): go straight to the part you need, or pass `find` with a few
  words to get only the passages that mention them, rather than reading slice
  after slice.
- Quote what the filing says, and link the document (`document` or the SEC.gov
  links from `get_filing`) so the user can check it.

## Events, 8-K items and exhibits

- `company_events` turns 8-K items and forms into named events, so one call
  answers "what happened". Its first page counts every matching event by type
  (`counts`): use that for "anything big?", and page with `nextCursor` for the
  rest. For companies it also gives the next 10-K or 10-Q and its estimated due
  date (`upcoming`): say it is an estimate.
- For executive and director changes, `role` (ceo, cfo, coo, president, chair,
  director, other_officer) and `change` (joined, left, role_changed) find the
  people directly. A result with `unread` has leadership events in the range
  not read yet: role and change cannot match them, so list those without the
  filters, or read their filings, before calling the answer complete.
- An 8-K's `items` say what it is about: `1.01` material agreement, `2.02`
  results, `5.02` officers or directors, `5.07` vote results, `7.01`
  Regulation FD, `8.01` other events, `9.01` exhibits. To list the 8-Ks
  themselves, `search_filings` takes `items` (e.g. `5.02`) across all companies
  or for some, and `exhibits` (e.g. `EX-2.1` merger agreements, `EX-10`
  contracts) for filings from 2025 on.
- Up to 10 tickers fit in one call, comma-separated, and `sic` (SEC's industry
  codes) narrows a search to an industry.

## IPOs, deals and insider trades

- `ipos` and `merger_deals` list filings by stage or status, one row each, with
  the same counts and paging as `company_events`. They do not hold price ranges,
  deal prices, termination fees or vote dates: read the filing (a 424B4 for the
  IPO price, a merger proxy for the terms and the meeting date).
- A deal shows under whoever filed each filing (a tender offer under its
  target). Buyer and target filings are not linked into one deal yet.
- Merger agreement exhibits are known for filings from 2025 on, so "announced"
  before 2025 rests on 425s, tender offers and going-private filings.
- Insider trades start in 2025: none before then means the data does not reach
  back, not that there were none. A row flagged `amountSuspect` has a price
  that is not a real price: quote its share count, not its dollars. `daysLate`
  is the days from trade to filing: a trade filed 30 or more days later is a
  late filing of an old trade, not a new one. A buy (code P) can be private or
  in an IPO: say "bought" unless the filing says "open market".
- For "how much" or "who bought the most", use `insider_stats` rather than
  adding up pages of `insider_trades`.

## What this data is not

- **SEC news is the SEC's own announcements**, not market news about a company.
  To say what an enforcement action charged or what a rule changes, pass the
  release's `id` to `get_sec_news` and read its text.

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
