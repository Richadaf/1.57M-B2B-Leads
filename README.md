## 1.57M B2B Leads — Folder Overview

This folder contains metadata summaries and schema notes for a large collection of B2B lead lists spanning many industries, roles, and geographies. Each `*.readme.md` describes the shape of a corresponding CSV (row counts and headers) to help you evaluate coverage and plan imports without opening very large files.

Use this README to understand what’s inside, common fields, schema variants, typical sizes, and safe, effective ways to work with the data.

## What’s inside

- **Leadership mega-sets**
  - `400,000 Business Executives - giveaway330k1` (~334k rows, 7 columns)
  - `40,000 EXEC Leads - usable_contacts124` (~40k rows, 49 columns)
  - `50,000 CEO LIST - 51-200 Employee ...` (~47k rows, 56 columns)
- **Industry- and region-specific contact sets** (most use an enriched 145-column schema)
  - Examples: `Accounting - UK 2`, `Agency - New York`, `Marketing Agency - US`, `Real Estate Agent - Texas`, `Staffing and Recruiting - US`, `Insurance - US`, `Commercial and Janitorial Cleaning - Texas`, `Merger and Acquisition - US`, `Digital Marketing - Seattle and Arlington`
- **Sector-wide compact datasets** (15-column schema)
  - `it services and it consulting_data`, `hospitals and health care_data`, `building construction_data`
- **Web presence and local business intelligence** (54-column schema)
  - `Kitchen_Remodeling_Top_871_900`
- **Specialty and social-rich person profiles** (62-column schema)
  - `fencing`, `coache, consultants, over 80k year`
- **Owner list** (13-column schema)
  - `Owner 10k - SUCCESS_OWNER_Batch2_25`

## Common fields (most lists)

- **Person**: first_name, last_name, job_title/job_level/seniority, email(s), phone(s), LinkedIn URL
- **Company**: company_name, website/domain, industry, revenue, staff_count, technologies
- **Location**: city, state/region, postcode/zip, country
- **Validation & status**: email_validation/status/confidence, quality/result, last_activity/created_at
- **Social**: LinkedIn, Facebook, Twitter, GitHub handles/URLs
- **Compliance & consent (where present)**: fields such as `pureb2b_consent`

## Schema variants

- **Enriched Contact (≈145 columns)**
  - Multi-email slots with validation (`Email 1..10`, validation, personal emails)
  - Multi-phone for contact and company (1..10)
  - Detailed contact and company location (street, city, state, zip, country, ISO codes)
  - Company profile (revenue, staff count, range, founded date, description, industry, website domain, LinkedIn ID)
  - Enrichment/CRM: `Seamless Username`, `CRM & Social`, `CRM Account ID`, list/source fields
- **Lean Prospecting (≈53 columns)**
  - Subset of the enriched schema: contact/company basics, 1–3 emails/phones, location, company profile
- **Executive (49 columns)**
  - Contact and company, HQ details, job area/function, consent timestamps
- **Giveaway Executives (7 columns)**
  - firstname, lastname, email, company, title, linkedin (+ an index column)
- **Social-Rich Profile (62 columns)**
  - Adds social networks, inferred salary, years of experience, skills, interests, birth-year, and profile summaries
- **Web Presence (54 columns)**
  - Website, categories, social handles, ad pixels, analytics tags, SEO schema, domain registration/expiration, Google/Yelp ratings
- **Compact Industry (15 columns)**
  - firstname, lastname, level, title, email, phone, companyName, website_or_domain, city, state, employee, revenue, industry, linkedin
- **Owner (13 columns)**
  - id, name, first_name, last_name, email, phone_numbers, email_status, title, company, industry, location, profile_pic, linkedin_url

## Typical sizes (examples)

- 334,088 rows: `400,000 Business Executives - giveaway330k1`
- 251,973 rows: `coache, consultants, over 80k year`
- 40,037 rows: `40,000 EXEC Leads - usable_contacts124`
- 24,562 / 24,097 / 21,367 rows: sector-wide compact sets (healthcare, IT services, construction)
- 9,978 rows: `Owner 10k - SUCCESS_OWNER_Batch2_25`
- 8,721 rows: `Kitchen_Remodeling_Top_871_900`
- 1,100–1,800 rows typical: regional/vertical enriched lists (e.g., `Agency - New York`, `Insurance - US`, `Commercial and Janitorial Cleaning - Texas`)

## How to work with the data

1) **Plan imports by schema**
   - Group files by the schema variants above. Import similar schemas together for easier normalization.

2) **Normalize and deduplicate**
   - Primary keys: normalized business email, LinkedIn URL
   - Secondary keys: `lower(trim(first_name)) + lower(trim(last_name)) + lower(trim(company_name))`
   - Keep the most recent or most complete record per key.

3) **Validate before outreach**
   - Use the built-in email validation fields when present. Re-verify emails and phones with your provider.
   - Respect `Email Status`/`Email Confidence` where available.

4) **Segment for relevance**
   - Filter by job_title/job_level/seniority, department, industry, company size/revenue, country/state/metro.

5) **Use responsibly**
   - Comply with laws and platform policies (e.g., GDPR, CAN-SPAM, CCPA, CASL). Honor do‑not‑contact and consent fields.

## Practical import tips

- **Spreadsheets**: Open individual CSVs in Excel/Numbers/Google Sheets. Large files import faster if you disable type auto-detection and set all fields to text.
- **Databases**: Load into SQLite/Postgres/BigQuery; index email and LinkedIn fields for joins and dedupe.
- **Pipelines**: Use a data frame tool to harmonize headers, map to your CRM schema, and export.

## Notes & caveats

- Some files include an empty header column (index). Handle during import.
- Header naming can vary by source; standardize to a consistent casing and naming convention.
- Certain lists include sensitive attributes (e.g., birth year, inferred salary). Restrict access and assess necessity.
- `*.readme.md` files summarize the CSV shapes. The CSVs share the same base names as these summaries.

## Attribution

Several summaries were generated by `csvhero 0.1.0`[https://github.com/richadaf/csvhero] to report row counts and headers only.


