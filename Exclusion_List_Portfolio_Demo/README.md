[Exclusion_List_Portfolio_Demo.xlsx](https://github.com/user-attachments/files/36577868/Exclusion_List_Portfolio_Demo.xlsx)
# Automated Lead Exclusion List (`Exclusion_List_Portfolio_Demo.xlsx`)

## Overview
An automated Excel & Power Query deduplication workbook built to filter outbound prospecting lists against an existing Salesforce account/lead exclusion list before upload. This portfolio demo uses **100% synthetic data** (`.example` domains and fictional company names) to showcase the transformation logic safely without exposing live CRM records.

## Workbook Architecture
| Tab / Table Name | Purpose |
| :--- | :--- |
| `Exclusion` | Reference list of existing Salesforce accounts/leads (`Company Name`, `Domain`). |
| `Table_Clay` | Raw prospecting import (`Company Name`, `Domain`, `Location`, `LinkedIn URL`). |
| `Merge1` / `Ready` | Cleaned, net-new qualified leads ready for outbound sequencing. |
| `Instructions` | Team usage guide covering paste-values shortcuts and refresh steps. |

## How the Power Query Pipeline Works
1. **Standardization:** Trims whitespace, normalizes text casing, and prepares both tables for reliable matching.
2. **Two-Stage Anti-Join Filtering:**
   * **Domain Match:** Removes leads whose domain already exists in `Exclusion` (even if the company name differs slightly, e.g., *Harborview Hospitality Group* vs. *Harborview Hospitality*).
   * **Company Name Match:** Catches duplicates where the company name matches even if the domain changed (e.g., *Lumina EdTech* at `lumina-app.example` vs. `luminaedtech.example`).
3. **Output:** Loads only unmatched, net-new companies to the `Ready` tab.

## Demo Results (Synthetic Dataset)
* **Raw Input (`Table_Clay`):** 10 leads
* **Excluded (Removed):** 5 duplicate accounts (4 caught by Domain, 1 caught by Company Name)
* **Qualified Output (`Ready`):** 5 net-new leads kept

## How to Use
1. Paste your Salesforce exclusion list into the `Exclusion` tab (**Paste Values** — `Ctrl + Shift + V`).
2. Paste your raw prospect list into the `Table_Clay` tab (**Paste Values**).
3. Go to **Data → Refresh All** (`Ctrl + Alt + F5`).
4. Export or copy the cleaned leads from the `Ready` tab.

## Workbook Governance
* Uses dynamic table references (`Excel.CurrentWorkbook()`) so queries survive sheet renames.
* Built to be distributed with **Review → Protect Workbook** enabled to prevent accidental hiding, deleting, or renaming of input tabs.
