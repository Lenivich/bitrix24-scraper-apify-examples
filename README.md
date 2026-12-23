# Bitrix24 Marketplace Scraper Examples

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![Memory](https://img.shields.io/badge/RAM-256%20MB-lightgrey.svg)
![Proxy](https://img.shields.io/badge/Proxy-Not%20required-success.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Sample exports, screenshots, and two minimal client scripts for the **Bitrix24 Marketplace Scraper** on Apify (`lenivich/bitrix24-marketplace-scraper`). It extracts app listings, install counts, pricing flags, REST API permission scopes, maintenance metrics, and developer contacts across 21 regional Bitrix24 storefronts via `httpx` and `beautifulsoup4` (no headless browser, proxy off by default).

**🚀 Run it on Apify:** [Bitrix24 Marketplace Scraper](https://apify.com/lenivich/bitrix24-marketplace-scraper)

![Bitrix24 Marketplace Scraper dataset overview](assets/2.png)

> 📌 **Repo scope:** only docs, sample files, and client scripts live here. The actor runs on Apify and its source code stays private.

## 📂 Repository contents

- [Dataset JSON](samples/dataset_bitrix24-marketplace-scraper_2026-12-22_08-00-01-152.json): 20 CRM apps from a default browse run (63 top-level fields)
- [Dataset CSV](samples/dataset_bitrix24-marketplace-scraper_2026-12-22_08-00-01-152.csv): raw Apify CSV export of the same run (20 rows, 186 columns, ~76 KB)
- [Market summary](samples/MARKET_SUMMARY.json): exported `MARKET_SUMMARY` record from Key-Value Store
- [Dataset screenshot](assets/2.png) and [input UI screenshot](assets/3.png)
- [Python script](examples/run.py) (`apify-client`) and [cURL script](examples/run.sh)

> ⚠️ **CSV flattening tip:** Apify flattens nested arrays in CSV exports, so `scopes` expands into `scopes/0/...`, `scopes/1/...`, etc. Because one app in this sample declares 37 API scopes, **63 JSON keys flatten into 186 CSV columns**. Stick to JSON if you parse data in code.

## ⚡ Quick start

Grab your API token in Apify Console (`Settings -> API & Integrations`) and export it as `APIFY_TOKEN`. Do not hardcode or commit it.

**Apify Console:** open [Bitrix24 Marketplace Scraper](https://apify.com/lenivich/bitrix24-marketplace-scraper), pick a region, category, sort order, and `Max Results`, then click Start. Export JSON, CSV, JSONL, Excel, XML, RSS, or HTML Table from the Dataset tab, and download `MARKET_SUMMARY` from Key-Value Store.

**🐍 Python:**

```bash
pip install apify-client
export APIFY_TOKEN="your_apify_token"
python3 examples/run.py
```

**💻 cURL:**

```bash
export APIFY_TOKEN="your_apify_token"
bash examples/run.sh
```

Both scripts write to `output.json` by default, or to a custom path passed as the first argument. `run.sh` calls `run-sync-get-dataset-items`, which works well for short runs; for bigger crawls, switch to the async `/runs` endpoint so the request does not time out.

![Bitrix24 Marketplace Scraper input UI](assets/3.png)

## ⚙️ Default input

Used by both scripts and the sample dataset:

```json
{
  "category": "crm",
  "maxItems": 20,
  "mode": "browse",
  "onlyChanged": false,
  "region": "com",
  "sortBy": "popularity",
  "searchQuery": "",
  "startUrls": [],
  "detailLevel": "standard",
  "solutionType": "all",
  "pricingType": "all",
  "updatedWithinDays": "",
  "requiredScope": "",
  "stateStoreName": "",
  "speed": "balanced",
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

<details>
<summary>⚙️ <b>Other options you can pass (click to expand)</b></summary>

- Modes: `browse`, `search` (`searchQuery`), `urls` (`startUrls`: app links, category/collection links, partner URLs, or bare app codes), `partners` (B2B developer profiles)
- Regions: `com`, `ru`, `de`, `eu`, `fr`, `es`, `it`, `pl`, `uk`, `com.br`, `mx`, `co`, `com.tr`, `in`, `cn`, `jp`, `id`, `vn`, `kz`, `by`, `uz` (`ae` auto-aliases to `com`), or multi-region via `regions`
- Categories & limits: `all`, `featured`, 12 global categories (plus `configuration` on CIS and `ai` on `.ru`); `sortBy` (`popularity`, `rating`, `newest`, `installs`, `relevance`); `maxItems` up to `10000`
- Detail & filters: `detailLevel` (`fast`, `standard`, `with_reviews`, `deep`), `solutionType` (`application`, `site`, `ready_crm`, `smart_script`, `bi_report`), `pricingType` (`free`, `subscription`, `paid`), `minInstalls`, `minRating`, `minReviews`, `updatedWithinDays` (`30`, `90`, `180`, `365`), `requiredScope`
- Monitoring & speed: `stateStoreName`, `onlyChanged`, `speed` (`safe`, `balanced`, `fast`); extra JSON overrides: `tag`, `maxInstalls`, `mobileOnly`, `premiumOnly`, `maxReviewsPerApp`, `concurrency`, `requestDelayMs`

</details>

## 📊 Sample snapshot & output fields

The files in `samples/` come from a default 20-app `crm` run on the `com` storefront in December 2026 (`Overview`, `Apps & Integrations`, `Developers (B2B)`, `Security & API Scopes`, `All fields` views in Apify UI). Live installs, update dates, and catalog totals shift over time, so check [MARKET_SUMMARY.json](samples/MARKET_SUMMARY.json) and the JSON dataset for exact figures.

> 💡 **Pricing note:** even though all 20 sample apps are labeled `free`, half of them set `hasInAppPurchases: true` (and some list actual USD/EUR pricing inside the description text).

<details>
<summary>📦 <b>All 63 top-level output fields (click to expand)</b></summary>

| Group | Fields |
| :--- | :--- |
| Identity | `recordType`, `appId`, `appCode`, `region`, `domain`, `title`, `url` |
| Vendor | `partnerId`, `partnerName`, `partnerUrl` |
| Categories | `solutionType`, `primaryCategory`, `categories`, `breadcrumbs` |
| Pricing | `pricingType`, `pricePolicyCode`, `pricePolicyLabel`, `isFree`, `bySubscription`, `hasInAppPurchases`, `priceAmount`, `currency`, `hasDiscount` |
| Listing flags | `labels`, `isPremium`, `premiumUntil`, `mobileSupported` |
| Stats and reviews | `installs`, `installTier`, `rating`, `reviewsCount`, `ratingBreakdown` (`1` to `5`), `positiveRate`, `negativeRate`, `developerReplyRate`, `latestReviewAt` |
| Maintenance | `version`, `publishedAt`, `updatedAt`, `releasesCount`, `daysSinceUpdate`, `maintenanceStatus` |
| API access | `scopesCount`, `fullAccessScopesCount`, `accessRiskLevel`, `scopes` (`name`, `description`, `accessLevel`) |
| Contacts | `supportWebsite`, `supportEmails`, `supportPhones`, `supportTelegram`, `supportWhatsApp`, `supportLinks`, `supportText` |
| Content and media | `shortDescription`, `description`, `installInstructions`, `iconUrl`, `screenshots`, `screenshotsCount` |
| Extra | `changelog`, `reviews`, `changes`, `scrapedAt` |

Quick glossary for the less obvious keys: `installTier` groups installs into ranges (`500-999`, etc.), `maintenanceStatus` flags `active`/`aging`/`stale` from `daysSinceUpdate`, `accessRiskLevel` (`low`/`medium`/`high`) reflects `fullAccessScopesCount`, and `changes` records diffs (including `installsDelta`) on monitored runs. In this free-apps sample, `priceAmount`, `currency`, `premiumUntil`, `supportText`, `installInstructions`, and `changes` are `null`, while `supportTelegram`, `changelog`, and `reviews` are empty arrays.

</details>

## 📌 Good to know & MCP

- **🔓 No proxy or Bitrix24 account needed** on public pages.
- **🔁 Monitoring & billing:** `onlyChanged: true` skips unchanged records when `stateStoreName` is set, but `apify-actor-start` still applies once per run.
- **🌍 Regional routing:** `bitrix24.ae` redirects to `.com`, so `ae` requests automatically route to `com`.

Plug it into MCP clients via Apify's MCP server:

```json
{
  "mcpServers": {
    "apify": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=lenivich/bitrix24-marketplace-scraper"
    }
  }
}
```

## 🔗 Bugs & more actors by Lenivich

Script broke, a field went missing, or a regional layout changed? Open an issue in [GitHub Issues](https://github.com/Lenivich/bitrix24-scraper-apify-examples/issues) with your input JSON and error output.

| Actor | Scope |
| :--- | :--- |
| [WHMCS Marketplace Scraper](https://apify.com/lenivich/whmcs-marketplace-scraper) | WHMCS modules, pricing, compatibility, and vendor profiles |
| [Internet Archive & Wayback Machine Scraper](https://apify.com/lenivich/internet-archive-scraper) | `archive.org` metadata, download links, OCR text, and Wayback Machine CDX snapshots |

---

The [MIT License](LICENSE) covers only the docs, sample exports, and client scripts here. The hosted actor source on Apify stays proprietary. Independent project, not affiliated with Bitrix24 or 1C-Bitrix.

Copyright (c) 2026 Lenivich •ᴥ•
