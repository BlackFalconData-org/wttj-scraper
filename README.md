# Welcome to the Jungle Jobs Scraper

Extract structured data from [welcometothejungle.com](https://welcometothejungle.com) — welcometothejungle.com — Europe's top tech & startup job board. Salary ranges, remote filters, and incremental change tracking across FR/EN/DE/ES markets.

**[Welcome to the Jungle Jobs Scraper on Apify →](https://apify.com/blackfalcondata/wttj-scraper)**

---

## Key features

**Search with filters** — Search by keyword and location. Filter by language / market, and more.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Structured data** — 12 fields per listing. Clean JSON output with consistent field naming. All fields always present — null when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from welcometothejungle.com on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from welcometothejungle.com.

---

## Quick start

```json
{
  "query": "software engineer",
  "maxResults": 50
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job search keywords, e.g. "software engineer". |
| `language` | enum | `"fr"` | WTTJ Algolia index language. Determines which market to search. |
| `countryCode` | string | — | Optional ISO 3166-1 alpha-2 country code to filter results, e.g. "FR", "DE", "GB". |
| `location` | string | — | Optional city name to filter results, e.g. "Paris". |
| `maxResults` | integer | `50` | Maximum total results to return. 0 = unlimited. |
| `descriptionMaxLength` | integer | `0` | Truncate job description to N characters. 0 = no truncation. |
| `compact` | boolean | `false` | Return core fields only (ideal for AI-agent / MCP workflows). |
| `incrementalMode` | boolean | `false` | Only emit new or changed jobs compared to the previous run. |
| `stateKey` | string | — | Stable identifier for the tracked universe. Required when incrementalMode is true. |

---

## FAQ

**Is it legal to scrape welcometothejungle.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information — the same data any visitor sees. Always review the site's terms of service for your specific use case.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Set `stateKey` to a stable string (e.g. `"wttj-en-developer"`) and it persists across runs.

**Which languages / markets are supported?**
French (`fr`), English (`en`), German (`de`), Spanish (`es`), and Czech (`cs`). Each language maps to a separate Algolia index with different job pools.

**Can I filter by country or city?**
Yes — use `countryCode` (e.g. `"FR"`, `"DE"`, `"GB"`) and `location` (e.g. `"Paris"`, `"Berlin"`) to narrow results. Both are optional.

**Does it return full job descriptions?**
Yes — WTTJ includes formatted job descriptions in search results. Use `descriptionMaxLength` to truncate if needed for token-limited pipelines.

**How is pricing calculated?**
$0.005 per actor start + $0.001 per result. A typical run of 100 jobs costs approximately $0.10.

---

## Known limitations

- Algolia's pagination limit caps results at ~1,000 per query (33 pages × 30 results). Narrow your query to stay within this ceiling.
- Contact data (email, phone) is not available — WTTJ directs candidates through its own apply flow.
- Language markets are separate indexes — a search in `en` will not return French-only listings even if the same company posts in both.
- Real-time listings only — no historical archive beyond what is currently live on WTTJ.

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://github.com/BlackFalconData-org/stepstone-scraper) — Job listings from 18 European portals
- [Indeed Job Scraper](https://github.com/BlackFalconData-org/indeed-job-scraper) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://github.com/BlackFalconData-org/glassdoor-job-scraper) — Glassdoor listings with company ratings

---

*Last updated: 2026 03*
