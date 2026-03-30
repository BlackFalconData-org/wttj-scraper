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

<!-- WRITE: 4-6 Q&A pairs relevant to this product -->

**Is it legal to scrape welcometothejungle.com?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check the target site's terms of service for your specific use case.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage.

---

## Known limitations

<!-- WRITE: 4-6 honest limitations -->

- <!-- WRITE: limitation 1 -->
- <!-- WRITE: limitation 2 -->

---

## Related products by Black Falcon Data

- [StepStone Scraper](https://github.com/BlackFalconData-org/stepstone-scraper) — Job listings from 18 European portals
- [Indeed Job Scraper](https://github.com/BlackFalconData-org/indeed-job-scraper) — Indeed job listings with salary data
- [Glassdoor Job Scraper](https://github.com/BlackFalconData-org/glassdoor-job-scraper) — Glassdoor listings with company ratings

---

*Last updated: 2026 03*
