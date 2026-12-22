# Bitrix24 Marketplace Scraper Examples

![Python](https://img.shields.io/badge/Python-3.12-blue.svg)
![Memory](https://img.shields.io/badge/RAM-256%20MB-lightgrey.svg)
![Proxy](https://img.shields.io/badge/Proxy-Not%20required-success.svg)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

Sample exports, field reference, screenshots, and minimal API client scripts for the hosted Bitrix24 Marketplace Scraper on Apify (`lenivich/bitrix24-marketplace-scraper`). The actor extracts app listings, pricing flags, REST API permission scopes, maintenance metrics, and developer contacts across regional Bitrix24 storefronts over direct HTTP requests.

Actor page: https://apify.com/lenivich/bitrix24-marketplace-scraper

This repository holds documentation, sample data, and client scripts only. The actor runs on Apify and its source code is proprietary.

## What is inside

- [Dataset JSON](samples/dataset_bitrix24-marketplace-scraper_2026-12-22_08-00-01-152.json): 20 CRM apps from a default browse run (63 top-level fields)
- [Dataset CSV](samples/dataset_bitrix24-marketplace-scraper_2026-12-22_08-00-01-152.csv): raw Apify CSV export of the same dataset (20 rows, 186 columns, ~76 KB)
- [Market summary](samples/MARKET_SUMMARY.json): aggregated summary exported from the `MARKET_SUMMARY` Key-Value Store record
- [Dataset screenshot](assets/2.png): `Overview` dataset table in Apify Console
- [Input screenshot](assets/3.png): actor input form (`Start Here` section)
- [Python script](examples/run.py): minimal Python client using `apify-client`
- [cURL script](examples/run.sh): minimal Bash script calling the synchronous Apify REST API

Apify flattens nested arrays during CSV export. Because `dgtor.rest_activity` declares 37 API scopes, columns expand from `scopes/0/...` to `scopes/36/...` (186 columns total, 6 empty in this sample). Use JSON for scripts and ETL pipelines.

![Bitrix24 Marketplace Scraper dataset overview](assets/2.png)

## Quick start

Get your personal API token from Apify Console (Settings -> API & Integrations) and set it as `APIFY_TOKEN`. Do not hardcode or commit the token.

### Apify Console

1. Open https://apify.com/lenivich/bitrix24-marketplace-scraper
2. Choose a region, category, sort order, and `Max Results`, then click Start.
3. Export results as JSON, CSV, JSONL, Excel, XML, RSS, or HTML Table from the Dataset tab, and download `MARKET_SUMMARY` from the Key-Value Store tab.

### Python

```bash
pip install apify-client
export APIFY_TOKEN="your_apify_token"
python3 examples/run.py
```

### cURL

```bash
export APIFY_TOKEN="your_apify_token"
bash examples/run.sh
```

Both scripts save the dataset to `output.json` by default, or to a custom path passed as the first argument. The Bash example uses `run-sync-get-dataset-items` for short runs. For larger crawls, switch to the async `/runs` endpoint.

## Default input

The sample dataset and both scripts in `examples/` use this payload:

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

![Bitrix24 Marketplace Scraper input UI](assets/3.png)

## Sample snapshot (2026-12-22)

Summary of the default `browse` / `crm` sample on the `com` storefront from [Market summary](samples/MARKET_SUMMARY.json) (910 total storefront apps, 409 in `crm`):

- Records and solution types: 20 apps (17 `application`, 3 `bi_report`), 0 premium
- Maintenance status: 19 `stale`, 1 `aging` (`fale_fcil_apoio_admi.public_links`, last updated `2026-03-26`). Oldest updates in sample: `bitrix.pbi_leads_en` and `bitrix.pbi_deals_en` (`2021-12-22`)
- Access risk level: 12 `high`, 4 `medium`, 4 `low`
- Most requested API scopes: `CRM` (15), `Users (minimum)` (10), `Chat and Notifications` (8), `Users (basic)` (6), plus 8 scopes requested by 5 apps each (`Lists`, `Business Processes`, `Tasks`, `Company structure`, `User custom fields`, `Data storage`, `Online Store`, `Payment systems`)
- Largest scope list: `dgtor.rest_activity` requests 37 scopes (27 full access, including `CRM`, `Users`, `Drive`, `Face recognition`, `Cash registers`, and `Chat and Notifications`), last updated `2022-05-14`
- Pricing caveat: all 20 apps are labeled `free`, yet 10 set `hasInAppPurchases: true` (all 10 are also `high` risk). Examples listing prices in descriptions: `crmthink.extrator` (`Price U$ 60,00`) and `supportpl_sp_z_oo.invoicing` (`EUR 360 (netto)`)
- Contacts and mobile: 11 of 20 expose direct email, phone, or WhatsApp details (`supportTelegram` is empty in this sample), or 12 of 20 including `supportWebsite`. 1 of 20 supports mobile (`remarkdigital.rules`)
- Installs and rating: 21,358 total installs (mean `1,067.9`, median `521.5`, range `41` to `5,568`), `5.0` average rating
- Top apps by installs: `atevicom.payment` (`Payment Calendar`, 5,568), `apikit.ikpi` (`KPI - Company Efficiency`, 2,700), `integrations24.stripeintegration` (`Stripe Integration`, 2,281)
- Top developers by installs: Atevi Systems LLC (5,568), Alaio, inc (4,732), Bitrix24 Integrations (4,035)

Dataset views available in the Apify UI: `Overview`, `Apps & Integrations`, `Developers (B2B)`, `Security & API Scopes`, `All fields`.

## Output fields (63 top-level keys)

| Group | Fields |
| --- | --- |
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

In this free-apps sample, `priceAmount`, `currency`, `premiumUntil`, `supportText`, `installInstructions`, and `changes` are `null`, while `supportTelegram`, `changelog`, and `reviews` are empty arrays.

## Bugs and requests

If a script fails, a field breaks, or a regional layout changes, open an issue in [GitHub Issues](https://github.com/Lenivich/bitrix24-scraper-apify-examples/issues) with the run input and error output.

## Other actors

- [WHMCS Marketplace Scraper](https://apify.com/lenivich/whmcs-marketplace-scraper): WHMCS Marketplace listings, pricing, compatibility data, and vendor profiles.
- [Internet Archive Scraper](https://apify.com/lenivich/internet-archive-scraper): archive.org item metadata, download links, and Wayback Machine CDX snapshots.

## License

The [MIT License](LICENSE) covers only the documentation, sample exports, and example scripts in this repository. The hosted actor source code on Apify is proprietary software owned by Lenivich.

This is an independent project and is not affiliated with, endorsed by, or sponsored by Bitrix24.

Copyright (c) 2026 Lenivich •ᴥ•
