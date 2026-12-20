# Public-Company Locations Sample: 100 Store, Branch and Office Locations of 25 Listed Companies

Free sample of [DevIntel Public-Company Locations](https://devintel.io/public-company-data): 100 physical locations
(stores, restaurants, bank branches, hotels, fuel stations and offices) of 25 companies listed on
US stock exchanges, in 18 countries. Each row is one location and carries the company's ticker,
exchange, CIK, LEI, FIGI and industry, the address, coordinates and building outline, and company and
area figures: revenue, public float, filer status, census area income and population, distance to the
company's own and competitors' locations, and public-record counts such as lawsuits, labor complaints,
federal contracts and lobbying spend.

The full dataset has about 1.4 million locations of 5,477 US-listed companies in more than 200
countries, 127 columns. This sample has 125 of them.

## How the rows were chosen

Four staffed locations (no ATMs, charge points or parcel lockers) of each of these 25
tickers, picked at random within each company and including locations outside the US where the company has them: AAPL, BAC, CMG, COST, CVS, DG, DPZ, HD, HLT, JPM, KR, LOW, LULU, MAR, MCD, NKE, SBUX, SHEL, TGT, TSLA, ULTA, WFC, WMT, XOM, YUM.

Company-level figures repeat on every row of the company. Fill rates below are for the **full
dataset**, not this sample.

## File

[`data/public_company_locations_sample.csv`](data/public_company_locations_sample.csv): UTF-8 CSV with a header row, 100 rows, 125 columns.
Coordinates use WGS84 (EPSG:4326); polygons are WKT. An empty cell means no value was found.

## Columns

| Column | Description | Filled (full dataset) |
|---|---|---:|
| `location_id` | Identifier of the location row | 100.0% |
| `company` | Company name as registered with the SEC | 100.0% |
| `ticker` | Primary stock ticker | 100.0% |
| `all_tickers` | All tickers of the company, separated by "; " (units, warrants and other classes included) | 100.0% |
| `exchange` | Exchange of the primary listing: NYSE, Nasdaq, TXSE or CBOE | 100.0% |
| `cik` | SEC Central Index Key of the company, 10 digits | 100.0% |
| `lei` | Legal Entity Identifier of the company | 96.8% |
| `isin` | ISIN of the primary listing | 88.7% |
| `sic` | SEC Standard Industrial Classification code of the company | 100.0% |
| `industry` | Title of the SIC code | 100.0% |
| `company_type` | operating company, foreign filer, blank check company, or no annual report on file | 100.0% |
| `state_of_incorporation` | State or country of incorporation, as filed with the SEC | 94.3% |
| `fiscal_year_end` | Month and day the fiscal year ends, MMDD | 99.6% |
| `latest_annual_report` | Form of the latest annual report: 10-K, 20-F, 40-F or 10-KT | 98.1% |
| `latest_annual_period` | Period end of the latest annual report | 98.1% |
| `company_website` | Company's main website | 84.8% |
| `brand` | Brand the location trades under | 91.0% |
| `location_name` | Name of the location | 97.0% |
| `store_number` | Company's own store or branch number | 70.3% |
| `location_type` | Kind of location, e.g. fast_food, branch, fuel, atm, hotel | 96.0% |
| `unstaffed_point` | True for ATMs, charge points, parcel lockers and other points without staff | 100.0% |
| `detail_level` | full: a store-level record with its attributes; basic: an office or site with address and coordinates only | 100.0% |
| `address` | Street address of the location | 97.9% |
| `city` | City | 94.0% |
| `state` | State, province or region code | 85.0% |
| `postcode` | Postal code | 81.9% |
| `country` | Country, ISO 3166-1 alpha-2 | 99.8% |
| `latitude` | Latitude, WGS84 | 98.2% |
| `longitude` | Longitude, WGS84 | 98.2% |
| `building_polygon` | Outline of the building at or nearest to the location, WKT | 76.9% |
| `poi_entity_id` | Id of the same place in the DevIntel Global POI dataset | 69.6% |
| `phone` | Phone number of the location | 53.1% |
| `website` | Web page of the location | 66.3% |
| `opening_hours` | Opening hours, OpenStreetMap opening_hours syntax | 48.8% |
| `email` | Email address of the location | 5.5% |
| `facebook` | Facebook page of the location | 9.1% |
| `twitter` | X (Twitter) account of the location or brand | 6.1% |
| `host_location` | Brand of the site the point sits in, e.g. the store a parcel locker or ATM is in | 7.2% |
| `figi` | FIGI of the company's primary US listing | 100.0% |
| `composite_figi` | Composite FIGI of the primary listing (all US venues) | 100.0% |
| `share_class_figi` | Share-class FIGI of the primary listing (worldwide) | 100.0% |
| `bloomberg_ticker` | Primary ticker in terminal style, e.g. "WMT US Equity" | 100.0% |
| `sector` | Broad sector derived from the SIC code; not GICS | 100.0% |
| `sic_division` | SIC division (letter and name) of the SIC code | 100.0% |
| `revenue` | Total revenue of the latest fiscal year on file, as reported | 98.6% |
| `net_income` | Net income of the same fiscal year, as reported | 98.7% |
| `total_assets` | Total assets at the end of the same fiscal year, as reported | 98.7% |
| `financials_period_end` | Last day of the fiscal year the three figures cover | 98.7% |
| `financials_currency` | Currency of the three figures (ISO 4217) | 98.7% |
| `shares_outstanding` | Shares outstanding, all common classes added together | 90.5% |
| `shares_outstanding_date` | Date of the share count | 90.5% |
| `public_float_usd` | Market value of shares held by non-affiliates, USD, from the annual report cover; not market capitalization. Empty where over three years old or not plausible | 80.8% |
| `public_float_date` | Date of the public float | 80.8% |
| `public_float_band` | Size band of the public float, not of market capitalization. Filled on the same rows as the public float | 80.8% |
| `hq_address` | Street address of the principal office on file | 100.0% |
| `hq_city` | City of the principal office | 99.3% |
| `hq_state` | State of the principal office, US offices only | 81.0% |
| `hq_postcode` | Postal code of the principal office | 96.3% |
| `hq_country` | Country of the principal office, ISO 3166-1 alpha-2 | 100.0% |
| `hq_phone` | Phone number of the principal office | 96.9% |
| `ein` | US employer identification number of the company | 79.3% |
| `former_names` | Earlier registered names with the date each one ended | 63.4% |
| `filer_category` | Large accelerated filer, Accelerated filer or Non-accelerated filer | 95.1% |
| `is_smaller_reporting_company` | True for an SEC smaller reporting company | 95.2% |
| `is_emerging_growth_company` | True for an emerging growth company | 95.2% |
| `company_description` | Short description of the company | 95.5% |
| `county_fips` | US county code (5-digit FIPS) at the coordinates | 59.1% |
| `county_name` | US county or county equivalent at the coordinates | 59.1% |
| `census_tract` | US census tract (11-digit GEOID) at the coordinates | 59.1% |
| `census_block_group` | US census block group (12-digit GEOID) | 59.1% |
| `cbsa_code` | Metropolitan or micropolitan area code; empty outside one | 56.2% |
| `cbsa_name` | Metropolitan or micropolitan area name | 56.2% |
| `cbsa_type` | Metropolitan or Micropolitan | 56.2% |
| `place_fips` | US census place code (7-digit GEOID) | 51.2% |
| `place_name` | Census place: incorporated city or census-designated place. Can differ from the postal city | 51.2% |
| `admin1_code` | First-level area outside the US, ISO 3166-2 where one exists | 38.3% |
| `admin1_name` | First-level area outside the US (state, province, region) | 38.3% |
| `admin2_code` | Identifier of the second-level area outside the US | 28.5% |
| `admin2_name` | Second-level area outside the US (county, district, ...) | 28.5% |
| `admin2_level` | What the second level is in that country, e.g. Department | 25.4% |
| `poi_match` | How poi_entity_id was found: id (carried over), name_distance (same name within 150 m), none. Empty where not checked (outside the US) | 59.4% |
| `naics_code` | NAICS 2022 code of the place, 2 to 6 digits | 41.2% |
| `naics_title` | Title of the NAICS code | 41.2% |
| `location_confidence` | Precision of the coordinates: rooftop, building, street or approximate | 98.2% |
| `shopping_center_id` | DevIntel Global POI id of the shopping center around it | 1.2% |
| `shopping_center_name` | Shopping center the location is in | 1.2% |
| `area_population` | People living in the census block group around the location, 2020-2024 estimate. US only | 59.1% |
| `area_median_age` | Median age in the block group, or the census tract where the block group has none, 2020-2024 estimate. US only | 58.8% |
| `area_median_income` | Median household income in USD in the block group, or the tract where the block group has none, 2020-2024 estimate. 250001 means 250,000 or more; 2499 means under 2,500. US only | 58.6% |
| `area_median_home_value` | Median value in USD of owner-occupied homes in the census tract, 2020-2024 estimate. 2000001 means over 2,000,000; 9999 means under 10,000. US only | 57.4% |
| `area_jobs` | Jobs located in the block group, 2024 (an older year in a few states). Empty where none are recorded. US only | 58.9% |
| `area_retail_jobs` | Retail jobs located in the block group, 2024 (an older year in a few states). US only | 58.9% |
| `county_avg_weekly_wage` | Average weekly wage in USD in the county, all industries, 2025. US only | 59.1% |
| `walkability_score` | Walkability of the block group from 1 (least) to 20 (most), from 2017-2020 data. US only | 59.0% |
| `county_new_business_applications` | Applications to start a business in the county in 2025. US only | 59.0% |
| `workplace_injuries` | Work injuries and illnesses recorded at the location in 2025, as reported by the employer. Empty where no report was matched, which does not mean zero | 1.6% |
| `nearest_own_location_miles` | Straight-line miles to the company's nearest other staffed location. Points within 50 metres count as the same site | 70.4% |
| `own_locations_5mi` | The company's other staffed locations within 5 miles, same site left out | 70.6% |
| `nearest_competitor_miles` | Straight-line miles to the nearest staffed location of another company in this table with the same 4-digit industry code. Companies not listed on a US exchange are not in the table. US only | 31.2% |
| `competitors_1mi` | Staffed locations of other companies in this table with the same 4-digit industry code within 1 mile. US only | 31.2% |
| `company_total_locations` | The company's staffed locations in this table; ATMs, charge points and other unstaffed points are left out | 100.0% |
| `company_state_count` | US states, including DC, where the company has a staffed location in this table | 100.0% |
| `company_country_count` | Countries where the company has a staffed location in this table | 100.0% |
| `company_avg_area_income` | Average of area_median_income over the company's staffed US locations, in USD | 96.1% |
| `lawsuits_as_defendant` | Federal civil lawsuits filed against the company, 2023 to 2026-09-30, counted where it is the first defendant named. A minimum: cases under a subsidiary's name can be missing. Empty means none found | 89.4% |
| `class_action_lawsuits` | The part of those lawsuits filed as class actions, 2023 to 2026-09-30. A minimum: cases under a subsidiary's name can be missing. Empty means none found | 74.5% |
| `benefit_plan_employees` | Active members of the company's largest US benefit plan, newest plan year on file (2023 to 2025). Not total headcount | 52.1% |
| `pollution_sites_in_violation` | US sites of the company with an environmental violation on record at 2026-12-13 | 72.7% |
| `pollution_penalties_5yr_usd` | Environmental penalties in USD at its US sites in the five years to 2026-12-13. A penalty shared with other defendants is counted in full | 72.7% |
| `lobbying_spend_usd` | Federal lobbying spend in USD reported for 2024 to 2026 | 72.2% |
| `visa_applications` | H-1B work visa applications certified for the company, FY2026 (2025-10 to 2026-09). An application is not a hire | 61.6% |
| `visa_median_salary_usd` | Median yearly salary in USD offered in those applications, FY2026 (2025-10 to 2026-09). Given from 3 applications up | 57.9% |
| `labor_complaints` | Unfair labor practice charges filed against the company, 2024 to 2026 (to 14 Dec). A charge is an allegation, not a finding | 51.4% |
| `fda_inspections_5yr` | Federal food and drug inspections of the company's sites, 2021-12-15 to 2026-12-11 | 15.7% |
| `fda_serious_outcomes_5yr` | The part of those inspections that led to official action, the most serious result, 2021-12-15 to 2026-12-11 | 15.7% |
| `federal_contracts_usd` | US federal contract value in USD, FY2024 to FY2026. Only the 10,000 largest recipients of each year are covered, so empty does not mean zero | 26.7% |
| `uninsured_deposits_usd` | Deposits above the insurance limit in USD at the company's US banks on 2026-09-30. Banks only | 13.6% |
| `bad_loans_pct` | Share of loans 90 days late or no longer earning interest, in percent, at the company's US banks on 2026-09-30. Banks only | 13.6% |
| `openings` | Reports of openings of the company's stores, plants or offices, 2024-01-01 to 2024-12-31. One opening can be in several reports. Reported, not confirmed | 55.0% |
| `closings` | Reports of closings, 2024-01-01 to 2024-12-31. One closing can be in several reports. Reported, not confirmed | 55.0% |
| `layoffs` | Reports of layoffs, 2024-01-01 to 2024-12-31. One layoff can be in several reports. Reported, not confirmed | 55.0% |
| `last_opening_date` | Date of the latest opening report, 2024-01-01 to 2024-12-31. Reported, not confirmed | 47.3% |
| `last_closing_date` | Date of the latest closing report, 2024-01-01 to 2024-12-31. Reported, not confirmed | 41.3% |
| `last_layoff_date` | Date of the latest layoff report, 2024-01-01 to 2024-12-31. Reported, not confirmed | 21.2% |
| `support_level` | How the report in latest_link is backed up: single report, several reports, or official notice nearby (a layoff notice of the company within 60 days, not proven to be the same event) | 55.0% |

The same descriptions are in [`schema.json`](schema.json) and [`datapackage.json`](datapackage.json).

## Quick start

```python
import pandas as pd

df = pd.read_csv("data/public_company_locations_sample.csv", dtype=str)
# Locations per ticker and US state
us = df[df["country"] == "US"]
us.groupby(["ticker", "state"]).size().sort_values(ascending=False).head(20)
```

```sql
-- DuckDB: average area income around each chain's US stores
SELECT ticker, count(*) AS stores, round(avg(area_median_income)) AS avg_area_income
FROM read_csv('data/public_company_locations_sample.csv')
WHERE country = 'US'
GROUP BY ticker ORDER BY avg_area_income DESC;
```

## Get the full data

The full table covers every company listed on a US exchange that has physical locations. It is sold
by quote: see [Public-Company Locations](https://devintel.io/public-company-data) for what it contains and
the [data shop](https://shop.devintel.io/datasets/public-company-locations) to request it. Questions and custom extracts: info@devintel.io.

## Licence and attribution

This sample is provided by DevIntel (Devintel LLC) for evaluating Public-Company Locations, under the
[DevIntel Data License](https://devintel.io/data-license). [`LICENSE.txt`](LICENSE.txt) holds the
data notice and the attribution that the open data in it requires; keep it with the file.
Company and brand names belong to their owners.

## Citation

DevIntel. *Public-Company Locations*, December 2026 release. Free sample of 100 rows. https://devintel.io/public-company-data
