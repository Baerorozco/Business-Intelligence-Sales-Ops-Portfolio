# Automated Lead Upload Auto-Formatter (`Lead_Upload_Autoformat`)

## Overview
An automated Excel & Power Query ETL workbook that cleans, standardizes, and reformats raw Apollo.io prospecting exports into Salesforce-ready import files in one refresh. Built to eliminate manual data scrubbing, enforce CRM phone/address validation rules, and filter out non-US leads before upload.

This portfolio demo uses **100% synthetic data** (`.example` domains, fictional names, and `555-01xx` phone numbers) to showcase the full transformation logic safely without exposing live CRM records.

## Workbook Architecture
| Tab / Query | Purpose |
| :--- | :--- |
| `Raw Leads` (`Table1`) | Raw prospecting export with unformatted phones, combined addresses, and mixed global leads. |
| `Ready` | Cleaned, US-only, Salesforce-formatted output ready for direct upload. |

## Power Query Pipeline (M Code Logic)
1. **Header Cleanup & Typing:** Trims/cleans column headers and sets explicit text types so leading zeros (such as East Coast ZIP codes) are preserved.
2. **Phone Extension Extraction:** Detects extensions across `Work Direct Phone`, `Mobile Phone`, and `Corporate Phone`, extracting them into the `Description` column (e.g., `Work Direct ext: 4102`) before stripping them from the phone fields.
3. **10-Digit Phone Standardization:** Strips symbols, spaces, country codes, and extensions, retaining clean 10-digit US numbers (`5555555555`) required by Salesforce.
4. **Priority Waterfall Consolidation:** Merges three phone columns down into two (`Phone` and `Mobile Phone`) using a deduplicated priority waterfall (`Work Direct` → `Mobile` → `Corporate`), then drops the redundant raw phone columns.
5. **Salesforce Schema Mapping:** Injects required constant columns (`Contact_Record_Type__c = "Advertiser"`, `LeadSource = "Outbound Prospecting"`) and blank template placeholders (`Marketing_Source__c`, `OwnerID`, `CampaignId`).
6. **Dynamic Address Parsing:** Splits combined address strings into `Address` (street), `City`, `State/Province`, and 5-digit `Zip/Postal Code`, handling records with or without `"United States"`, ZIP+4 suffixes, or missing fields.
7. **US-Only Geographic Filtering:** Filters out international leads (e.g., Germany, Netherlands, UK, Switzerland, India, Australia) using a full US states & territories list while safely preserving blank/null rows.
8. **Column Expansion & Cleanup:** Expands parsed address attributes, drops helper columns, and enforces final data types.
9. **Header Alignment:** Reorders and renames columns (`Job Title` → `Title`, `First Name` → `FirstName`, `Last Name` → `LastName`) to match the exact Salesforce import template.

## Demo Results (Synthetic Dataset)
* **Raw Input (`Raw Leads`):** 9 leads (including 2 international leads, 3 phone extensions, and blank email records)
* **Filtered Out:** 2 international leads (Germany, Netherlands)
* **Cleaned Output (`Ready`):** 7 US-only leads with standardized 10-digit numbers, extracted extensions in `Description`, parsed 5-digit ZIP codes, and preserved phone-only (missing-email) leads

## How to Use
1. Paste your raw Apollo.io export into the `Raw Leads` tab (**Paste Values** — `Ctrl + Shift + V`).
2. Go to **Data → Refresh All** (`Ctrl + Alt + F5`).
3. Copy or export the cleaned rows from the `Ready` tab for Salesforce upload.

## Portfolio Screenshots
* **M Code Pipeline (Steps 1–6):** `Lead_Upload_Autoformat_M-Code.jpg`
* **M Code Pipeline (Steps 6–9):** `Lead_Upload_Autoformat_Cleaned_Cont.png`
* **Before (Raw Input):** `Lead_Upload_Autoformat_Raw.png`
* **After (Salesforce-Ready Output):** `Lead_Upload_Autoformat_Cleaned.jpg`<img width="2956" height="2074" alt="Lead_Upload_Autoformat_M-Code" src="https://github.com/user-attachments/assets/ac0f81f5-f345-455f-af9e-67b517c55915" />
* <img width="2949" height="2077" alt="Lead_Upload_Autoformat_Cleaned_Cont" src="https://github.com/user-attachments/assets/fa58ce9a-5ded-401c-adbe-d0975715f3e3" />
* <img width="3822" height="2010" alt="Lead_Upload_Autoformat_Raw" src="https://github.com/user-attachments/assets/6213702c-a40a-4a68-9bf5-13854d8145a9" />
* <img width="3832" height="2007" alt="Lead_Upload_Autoformat_Cleaned" src="https://github.com/user-attachments/assets/bb94077e-4f76-480a-8ec4-18278c40f5c3" />


