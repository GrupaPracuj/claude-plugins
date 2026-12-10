# Pracuj.pl

Search current job offers from Pracuj.pl and open the ones you like on Pracuj.pl.

Pracuj.pl helps you find job offers in Poland without leaving the conversation. Describe what you are looking for in your own words: role, city, remote or hybrid work, contract type or salary range. You get matching offers as cards with the key details, can narrow the results with follow-up questions or compare two or three offers side by side, and open the ones you like on Pracuj.pl to apply there.

## What's included

| Component | Details |
|---|---|
| MCP server | `pracuj.pl` → `https://filtrujacyfranciszek.pracuj.pl/mcp?client=claude` (streamable HTTP, no authentication) |
| Skill | `pracuj-job-search` — maps natural-language requests to search filters, shows results and offer details |

### MCP tools (all read-only)

- `search_job_offers` — filtered, paginated search by keywords, city (with radius), category, seniority, contract type, work schedule, work mode, employer, salary and publication date.
- `get_job_offer_details` — full offer details by offer id.
- `get_dictionary_elements` — filter ids/codes (categories, position levels, contract types, work schedules, work modes).

In apps that support MCP Apps (Claude Desktop, claude.ai) the server shows its own UI: a carousel of offer cards and an offer details card, with Claude's comparison table and offer text under them. Where there is no UI (Claude Code), the comparison table with offer links is the whole result.

## Installation

```bash
claude plugin marketplace add GrupaPracuj/claude-plugins
claude plugin install pracuj-pl@grupa-pracuj
```

Or load locally for testing:

```bash
claude --plugin-dir ./pracuj-pl
```

## Example prompts

- "Find full-time category C driver jobs in Kraków, starting immediately."
- "Sales representative jobs near Poznań, no own car needed."
- "I'm an experienced .NET developer looking for a job, preferably remote."

## Scope

The plugin only searches job offers on pracuj.pl. It does not write CVs or cover letters, give general career advice, or apply on your behalf — to apply, use the offer link.

## Privacy and terms

The plugin sends only search filters and offer identifiers to the pracuj.pl API; no personal data is required.

- Privacy policy: https://grupapracuj.pl/prywatnosc/polityka-prywatnosci
- Terms of service: https://grupapracuj.pl/prywatnosc/regulamin
- Support: https://pomoc.pracuj.pl/hc/pl

## License

[Apache License 2.0](LICENSE)
