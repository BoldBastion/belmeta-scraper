[Belmeta Scraper](https://apify.com/unfenced-group/belmeta-scraper?fpr=data)

# Belmeta Scraper

![Belmeta Scraper](https://images.apifyusercontent.com/0Xy_6qCsBuDuD-V2C82F8FwLpsaCpgEoTk4oBDqMsLA/w:1800/cb:1/aHR0cHM6Ly9pLmltZ3VyLmNvbS9GQUlRSDJLLnBuZw.webp)
Extract job listings from [Belmeta](https://www.belmeta.com) — Belgium. Part of the **[Unfenced Group](https://apify.com/unfenced-group)** European job board scraper portfolio.

## What it does

Scrapes job listings from Belmeta, including job title, company name, location, salary and full job description. Results are delivered as structured JSON — ready for use in pipelines, spreadsheets or HR tools.

## Input

| Field | Type | Description |
| --- | --- | --- |
| `keyword` | string | Job title or keyword to search for (e |
| `location` | string | City or region (e |
| `dateRange` | string | Only return jobs posted within this many days (e |
| `maxItems` | integer | Maximum number of job listings to return |
| `fetchDetails` | boolean | Visit each job detail page for full description and company info |
| `skipDuplicates` | boolean | Skip jobs already seen in previous runs (cross-run deduplication) |
| `startUrls` | array | Specific Belmeta search URLs |

## Output

Each result includes:

- **title** — job title
- **company** — employer name
- **location** — job location
- **publishDate** — when the listing was posted
- **url** — direct link to the listing
- **descriptionText** — full job description (plain text)
- **salaryMin / salaryMax** — salary range where available
- **contractType** — employment type

## Pricing

**$1.50 per 1,000 results.** No subscription required — pay only for what you scrape.

## Part of a larger portfolio

This actor is one of 100+ job board scrapers maintained by Unfenced Group, covering job markets across Europe and beyond. [View the full portfolio](https://apify.com/unfenced-group).

## Notes

Belgian job aggregator covering multiple platforms.