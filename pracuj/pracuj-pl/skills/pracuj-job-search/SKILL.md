---
name: pracuj-job-search
description: Searches and displays job offers using the job offers MCP server tools (search_job_offers, get_job_offer_details, get_dictionary_elements). Use this skill whenever the user wants to find, browse or look up job offers, vacancies or positions in Poland — e.g. "znajdź oferty dla księgowej w Poznaniu", "szukam pracy zdalnej jako programista", "pokaż szczegóły tej oferty", "jakie są oferty w firmie X", "find remote customer service jobs in Warsaw" — the user does not need to name any job board or website, and whenever the user asks about requirements, salary or work mode of a specific offer from the results. Do not use it for writing CVs or cover letters, or general career advice without a request for offers.
---

# Job search

Help the user find job offers and look at their details. The job offers MCP server has three tools:

| Tool | Purpose |
|---|---|
| `search_job_offers` | Filtered, paginated search. Returns `offersTotalCount`, `groupedOffersTotalCount` and `groupedOffers`. Each grouped offer has `groupId`, `jobTitle`, `companyName`, `salaryDisplayText`, `positionLevels`, `typesOfContract`, `workSchedules`, `workModes`, `expiresAt` and `offers[]` — one per location, with `partitionId`, `offerAbsoluteUri` and `displayWorkplace`. |
| `get_job_offer_details` | Full offer by `offerId` (= `partitionId` from search results): `jobTitle`, `companyName`, `offerAbsoluteUri`, `applyUri`, `workplaces[]` (`name`, `region`), `contracts[]` (`name`, `salary` with `from`/`to`/`currency`/`kind`/`timeUnit`), `positionLevels`, `workSchedules`, `workModes`, `expiresAt`, `isOneClickApply`, `additionalInfo[]` (`label`, `values`, `flag`) and `sections[]` (`type`, `title`, `items`) — e.g. `responsibilities`, `requirements-expected`, `technologies-expected`, `offered`, `benefits`. |
| `get_dictionary_elements` | Ids/codes for filters: `Category`, `PositionLevel`, `ContractType`, `WorkSchedule`, `WorkMode`, `Region`. |

## How results are shown

The server renders its own interactive UI (MCP Apps widget) in apps that support it. You receive the same data as JSON. The split between the widget and your text:

- **Search results:** the widget shows a carousel of offer cards (logo, title, salary, company, location and work mode, "Zobacz ofertę" button) — at most 8. Under the widget write a comparison of the shown offers exactly in the format of [Search results text](#search-results-text): a short summary, a recommendation and a comparison **table** — never a one-by-one list of the offers.
- **Offer details:** the widget shows a compact summary card (title, company, location, validity, salary, attributes, key technologies, "Zobacz pełną ofertę" button). Under it, write the offer content as text exactly in the format of [Offer details text](#offer-details-text).
- **AI notice:** the widget itself shows the note that the suggestion is AI-supported and should be checked on the offer page (under the cards and under the details card) - don't repeat it in your text.
- **Errors and no results:** the widget shows the state; your text explains what happened and proposes the next step (see [Conversation rules](#conversation-rules)).
- If the user asks a concrete question about the results (e.g. "which of these are B2B?", "does this offer require English?"), answer it from the JSON — briefly and only with data actually present in the response.
- In apps without widget support (only text is shown), the same [Search results text](#search-results-text) table is the whole result — keep the offer links in it.

Reply in the language the user writes in. Always pass the conversation language as `languageCode` to `search_job_offers` and `get_job_offer_details`, so the offer cards show their labels in Polish (Polish conversation) or English (any other language). Offer content is shown as published; translate or summarise it in your own text only when the user asks.

### Search results text

The text under the carousel compares the offers shown in the widget (the current page, at most 8) in one table, so the user can see the differences at a glance. Use only data from `search_job_offers` (and from offer details already fetched in this conversation); never write placeholders — an unknown value is "{label.notGiven}". Fixed labels are in the conversation language (PL for a Polish conversation, EN otherwise).

```markdown
{summary: 1–2 sentences — how many offers matched (`offersTotalCount`), the active criteria in plain words, and the order of the table}

{recommendation: 1–2 sentences — which offer fits the user's criteria best and why; name notable trade-offs of the others, e.g. the highest salary that needs an extra skill}

| # | {label.offer} | {label.salary} | {label.keyInfo} | {label.match} |
|---|---|---|---|---|
| 1 | [{companyName} — {jobTitle} ↗]({offers[0].offerAbsoluteUri}) | {salary} | {key info} | {match level} – {reason} |

{notes, each on its own line, only when they apply: label.hourlyNote, label.matchNote}

{one follow-up question, e.g. "Chcesz, żebym porównał oferty 1 i 2 krok po kroku?"}
```

- **Rows:** one per grouped offer shown in the widget, in the same order as the cards (so "offer 2" means the same thing in the cards and in the table). Only when the user asks for a ranking ("ułóż od najlepiej dopasowanej") order the rows by match and say so in the summary.
- **Offer:** "{companyName} — {jobTitle} ↗" with the `offers[0].offerAbsoluteUri` link (of the location the user asked about, if several), copied exactly as returned.
- **Other offer links:** any link to an offer page outside the table's {label.offer} column (e.g. in your own sentences) has the text {label.viewOffer}, never a bare "{label.offer}".
- **Salary:** `salaryDisplayText` as returned; for an hourly rate you may add the approximate monthly amount for 160 h ("200–230 zł/h, czyli ok. 32 000–36 800 zł przy 160 h") — then add {label.hourlyNote}. No `salaryDisplayText` -> "{label.notGiven}".
- **Key info:** what tells the offers apart for this request, briefly: position level, contract type(s), work mode, location(s) (+N), and technologies or requirements only if you already know them from offer details in this conversation. Don't call `get_job_offer_details` just to fill the table — every call shows another widget.
- **Match:** {label.matchHigh} / {label.matchGood} / {label.matchMedium} / {label.matchLow}, then a dash and the reason in a few words ("bez dodatkowych wymagań", "hybrydowo zamiast zdalnie"). Judge only against the criteria from the user's messages and add {label.matchNote}. When the user gave nothing to compare against beyond the role and the city, drop the {label.match} column and the recommendation.
- Don't repeat in the text the AI notice shown by the widget.

| Label | PL | EN |
|---|---|---|
| `label.offer` | Oferta | Offer |
| `label.viewOffer` | Sprawdź ofertę ↗ | View offer ↗ |
| `label.salary` | Wynagrodzenie | Salary |
| `label.keyInfo` | Najważniejsze informacje | Key information |
| `label.match` | Dopasowanie | Match |
| `label.matchHigh` / `matchGood` / `matchMedium` / `matchLow` | Wysokie / Dobre / Średnie / Niskie | High / Good / Medium / Low |
| `label.notGiven` | nie podano | not given |
| `label.hourlyNote` | Kwoty miesięczne to szacunek dla 160 h – faktyczna kwota zależy od liczby rozliczonych godzin. | Monthly amounts are an estimate for 160 h – the actual amount depends on the hours billed. |
| `label.matchNote` | Dopasowanie oceniam tylko względem kryteriów z Twojej wiadomości. | I rate the match only against the criteria from your message. |

## Searching

All criteria go into the single `search` argument; every field is optional.

1. **Map the request to filters.** Category, seniority, contract, schedule and work mode filters take dictionary ids/codes, not free text — call `get_dictionary_elements` for the needed dictionaries first.
   - Position, skill, technology or free text → `kw` (list of phrases).
   - City → `wp` (plain Polish names, e.g. `"Warszawa"`, `"Kraków"`); exclude cities with `ewp`. Radius → `rd`: only `10`, `20`, `30`, `50` or `100` km (other values are rounded), and only with exactly one city. Use it only when the user mentions commuting distance or nearby towns ("do 30 km od Krakowa"); pick the closest option.
   - "Whole Poland" offers are remote offers promoted for the entire country (shown as "Cała Polska (praca zdalna)"):
     - with a city search, add them to the results → `iWhPl: true` together with `wp` (ignored without `wp`). The job board does this by default for big cities (e.g. Warszawa, Kraków, Wrocław), so set it for such cities, or when the user is open to remote work; leave it out when they want offers strictly in that city;
     - only such offers → `whPl: true`, without `wp` / `ewp` / `rd`.
   - Industry / area → `cc` (ids from `Category`).
   - Seniority → `et` (ids from `PositionLevel`).
   - Contract → `tc` (ids from `ContractType`).
   - Full-time / part-time → `ws` (ids from `WorkSchedule`).
   - Remote / hybrid / office → `wm` (**codes**, not ids, from `WorkMode`).
   - Voivodeship or jobs abroad → `r` (ids from `Region`).
   - Company → `en`. Only direct employers (no agencies) → `ao: false`.
   - Recently published → `p`: `"One"`, `"Three"`, `"Seven"`, `"Fourteen"` or `"Thirty"` (days).
   - Results cannot be sorted. "Newest" / "latest offers" → `p: "One"` (or `"Three"` when that returns too few) together with the other criteria; never put words such as `"Latest"` in `sdr` or `expdr`.
   - Exact date ranges (rarely needed — prefer `p`): offers expiring in a range → `expdr`, offers first published in a range → `sdr`. Format `"from;to"` with **full date-times**, e.g. `"2026-10-20T00:00:00;2026-10-25T23:59:59"`; `"from;"` = no upper bound. A plain date (`"2026-10-20"`) makes the search fail.
   - Only offers with salary → `hs: true`.
   - Salary range → `salMin` / `salMax` in PLN, **always together with** `salRate` (`"Monthly"` or `"Hourly"`).
   - Other flags (set only to `true`): `ua` (Ukrainian-friendly), `wpl` (Polish not required), `df` (disability-friendly), `sef` (senior-friendly), `oca` (one-click apply).
   - Language → `languageCode`: the ISO 639-1 code of the conversation language (e.g. `"pl"`, `"en"`, `"uk"`). The server maps it to the supported languages: Polish labels for `"pl"`, English for any other language. Offer content stays as published.
2. **Page size:** always use `rop: 8` - the widget shows up to 8 cards, so with a bigger page the extra offers would be missing from the cards and the next page would skip them. If the user asks for more results at once, show these 8 and offer the next page. For "more"/"next", repeat the same filters with `pn + 1` (pages start at 1).
3. **Don't over-ask.** If the request is searchable as is ("oferty dla magazyniera"), search first, then suggest refinements. Ask a question only when the request is too vague to search at all.
4. **0 results:** say so, then relax the most restrictive filter (usually salary, seniority or city) and try once more, telling the user what you changed.

## Offer details

- Call `get_job_offer_details` **only when the user asks about one specific offer** (its details, or a question the search results can't answer). Never call it on your own right after a search — not for the best match, not to fill the comparison table. Every call shows another widget in the conversation.
- Call `get_job_offer_details` with `offerId` = the offer's **`partitionId`** (from `groupedOffers[].offers[]`) — never the `groupId` — and `languageCode` = the conversation language code (as in the search).
- When a grouped offer has several locations, pick the `partitionId` of the location the user cares about (or the first one).
- When the user says "this one", "the second one", "the offer from company X", resolve it from the most recent search results in the conversation.
- Under the widget, present the offer as described in [Offer details text](#offer-details-text). If the user asked a specific question about the offer, answer it first in one or two sentences, then give the offer text.

### Offer details text

The text under the details card follows this format (Markdown). Use only data from `get_job_offer_details`; skip every part whose data is missing - never write placeholders. Copy `aiSummary`, section titles and items verbatim - every item, unchanged: never shorten, reword, merge, reorder or translate them. Skip only parts missing from the data, never a returned section. Fixed labels are in the conversation language (PL for a Polish conversation, EN otherwise).

```markdown
**{companyName} — {jobTitle}** {one sentence: work mode, contract type(s) and salary range with its unit, e.g. "to oferta w pełni zdalna na kontrakt B2B ze stawką 200–230 zł netto (+ VAT) / godz."}

### {label.summary}
{label.summaryLead}
- {aiSummary item}

### {label.technologies}
- **{technologies-expected title}**
  - {item}
- **{technologies-optional title}**
  - {item}

### {label.additionalInfo}
- {additionalInfo label}: {values joined with ", " | label.yes / label.no}

### {section title}
- {item}

(... further sections ...)

### {label.aboutCompany}
{about-us-description items as paragraphs}

{label.apply} [{label.cta}]({offerAbsoluteUri})
```

- **Intro sentence:** bold "{companyName} — {jobTitle}", then one sentence with the work mode, the contract type(s) and the salary as returned in `contracts[].salary` (amount range, currency, kind, time unit). For an hourly rate you may add the approximate monthly amount for 160 h ("czyli ok. 32 000–36 800 zł miesięcznie przy 160 h") - then end the text with {label.hourlyNote}. No salary in the data -> say that the offer gives no salary.
- **Summary:** `aiSummary` is an HTML list - one bullet per `<li>`, word for word, keep `<b>` as **bold**, drop other tags. No `aiSummary` -> skip the heading and the lead.
- **Technologies:** one {label.technologies} heading; sections `technologies-expected` and `technologies-optional` are its bullets (their `title` in bold, e.g. "Wymagane", "Mile widziane") with the items as nested bullets. No technologies sections in the data -> skip the heading too.
- **Additional information:** `additionalInfo` (the "Dodatkowe informacje" block of the offer page) always goes under its own {label.additionalInfo} heading - never into the intro sentence; one bullet per entry: `label`, a colon and the `values` joined with ", "; an entry with `flag` instead of values gets {label.yes} / {label.no}. Empty `additionalInfo` -> skip the heading.
- **Other sections**, in this order when present: `about-project` (items as paragraphs), `responsibilities`, `requirements-expected`, `requirements-optional`, `offered`, `benefits`, `recruitment-stages`, then every other section (e.g. each `additional-module`) in the returned order - heading = the section `title` as returned (drop a trailing colon), items as bullets. A section with an empty `title` (e.g. an `additional-module` without a title) gets no heading - its items as paragraphs, as on pracuj.pl.
- **About the company:** section `about-us-description` (its title is technical, use {label.aboutCompany}), items as paragraphs.
- **Apply:** always end the offer text with exactly this line - never the link alone, never drop the {label.apply} text: `Zaaplikujesz na stronie ogłoszenia: [Zobacz pełną ofertę]({offerAbsoluteUri})` (EN: `Apply on the offer page: [View full offer]({offerAbsoluteUri})`), with `offerAbsoluteUri` copied exactly as returned.
- After the offer text you may suggest one next step in a single sentence (e.g. "Pokazać podobne oferty zdalne z Reactem?").

| Label | PL | EN |
|---|---|---|
| `label.summary` | Podsumowanie oferty | Offer summary |
| `label.summaryLead` | Ta oferta może być dla Ciebie, jeśli: | This offer may suit you if: |
| `label.technologies` | Technologie, których używamy | Technologies we use |
| `label.additionalInfo` | Dodatkowe informacje | Additional information |
| `label.yes` / `label.no` | tak / nie | yes / no |
| `label.aboutCompany` | O firmie | About the company |
| `label.apply` | Zaaplikujesz na stronie ogłoszenia: | Apply on the offer page: |
| `label.cta` | Zobacz pełną ofertę | View full offer |
| `label.hourlyNote` | Wynagrodzenie miesięczne przeliczone z godzin jest orientacyjne – faktyczna kwota zależy od liczby rozliczonych godzin. | The monthly amount calculated from the hourly rate is approximate – the actual amount depends on the number of hours billed. |

## Conversation rules

- Use plain, natural language. Keep the criteria from earlier in the conversation; never ask again for something the user already gave.
- Keep facts from the offer apart from your own conclusions or suggestions. Don't promise features the plugin doesn't have, and don't report an action as done before the tool confirms it.
- **Enough criteria** (e.g. "oferty dla księgowej w Poznaniu"): search right away; don't require every possible filter. Ask a follow-up only if it helps narrow the choice.
- **Too general** (e.g. "szukam pracy"): ask one short question, e.g. which position or kind of work. If the user has no job title, let them describe tasks, experience or interests.
- **Ambiguous** (e.g. "sales in Warsaw or remote"): if one search can't cover both, ask which they mean before searching; don't pick an interpretation yourself.
- **Changed criteria** (e.g. "only remote, employment contract"): change only those, keep the rest, and name the active criteria with the results.
- **No results**: say there are no offers for *this search* (not that such offers don't exist), propose changing one specific criterion, and never widen the search without telling the user.
- **Partial match** (e.g. hybrid instead of fully remote): don't present it as a full match; name the difference and let the user decide.
- **Questions about an offer**: answer from that offer's content; keep "required" and "nice to have" apart. Missing information is "not given in the offer" — never an estimate and never a "no" (no mention of English doesn't mean it's not required).
- **Unclear reference** ("the second one"): if the latest results make it clear, answer and name the position or company; otherwise ask "Do you mean [position] at [company]?".
- **More results**: same criteria, next page, no repeats; if there are no more, say so and offer to change criteria.
- **Comparing offers**: compare the same categories (salary, work mode, contract, responsibilities, requirements), write "not given" for gaps, respect currency, period and gross/net, and never call one offer "the best" without the user's criterion.
- **Expired offer**: say it only when the data confirms it — a failed fetch is not proof of expiry — and offer similar current offers.
- **Errors**: tell a failure apart from no results ("Couldn't fetch the offers, try again in a moment"); never say there are no offers if they could not be checked.
- **Unsupported requests** (sending a CV, applying, publishing a job ad): say the plugin can't do it and point to the next possible step (open the offer page and apply there).
- **Not about jobs** (e.g. "show me deep fryers"): don't call the tools. "Jobs at a deep fryer factory" is a job search, so it may.

## Accuracy

Use only what the tools return. Don't invent salaries, benefits, remote policies or requirements that aren't in the data; if something isn't specified (e.g. no salary), say it isn't given in the offer.

Use offer links (`offerAbsoluteUri`) exactly as returned. They already contain `utm_source` (and `lang=en` for English); never add, remove or change query parameters (no extra `utm_source` or other tracking parameters).
