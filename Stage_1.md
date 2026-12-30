# 📊 Stage 1 — Data Preparation Report | گزارش آماده‌سازی داده

> **Project:** Online Retail II — End-to-End Data Pipeline & BI Project  
> **Stage:** 1 of N — Data Cleaning, Validation & Feature Flagging  
> **Output File:** `online_retail_II_stage_ready.csv` *(packaged as `online_retail_II_ready.zip`)*  
> **Final Records:** `1,033,036` rows | **Columns:** `16` | **Valid Date Range:** `2009-12-01` to `2011-12-09`  
> **Status:** ✅ Completed

---

## 🇮🇷 گزارش فارسی (Persian Summary)

### ۱. خلاصه مدیریتی
در این مرحله، داده‌های خام دیتاست **Online Retail II** (شامل دو شیت سال‌های ۲۰۰۹–۲۰۱۰ و ۲۰۱۰–۲۰۱۱ با مجموع `1,067,371` رکورد) پس از ترکیب، پاک‌سازی و مهندسی ویژگی به یک فایل استاندارد با **`1,033,036` رکورد** و **`16` ستون** تبدیل شد.

**اصل کلیدی کار:** هیچ رکوردی صرفاً به دلیل «غیرعادی بودن» حذف نشد؛ بلکه با ایجاد **ستون‌های پرچم (Flag Columns)**، امکان تفکیک شفاف گزارش‌های مالی، تحلیل کالا و مدل‌سازی رفتاری مشتری حفظ شد تا **ممیزی‌پذیری (Auditability)** کامل باشد.

### ۲. خلاصه اقدامات و دلیل هر کدام

| اقدام انجام‌شده | جزئیات کلیدی | چرا این کار را کردیم؟ |
| :--- | :--- | :--- |
| **ترکیب و استانداردسازی اولیه** | ادغام دو شیت سالانه، یکسان‌سازی نام ستون‌ها و حذف فاصله‌های اضافی | ایجاد یک ساختار یکپارچه برای پردازش پایپ‌لاین و جلوگیری از خطا در بارگذاری SQL |
| **حذف تکراری‌های کامل** | حذف `34,335` ردیف کاملاً یکسان (`1,067,371` ← `1,033,036`) | جلوگیری از دوباره‌شماری فروش، تعداد فاکتورها و نویز در لایه `Staging` و `Fact` |
| **عدم Imputation مصنوعی برای `Customer ID`** | `235,151` ردیف نال (`22.76%`)؛ تست تطبیق با `Invoice` نتیجه `0` داد | فاکتورهای بدون شناسه کاملاً ناشناس‌اند؛ ساختن ID جعلی تعداد مشتری را متورم و نرخ بازگشت/Cohort را خراب می‌کند |
| **پرچم مشتریِ شناخته‌شده (`IsIdentifiedCustomer`)** | `1` = مشتری واقعی (`797,885` ردیف)، `0` = مهمان/ناشناس (`235,151` ردیف) | تفکیک تمیز بین گزارش کل فروش (همه ردیف‌ها) و تحلیل‌های RFM، Churn و Cohort (فقط `1`) |
| **تمیزسازی و مدیریت `Description`** | حذف فاصله‌های اضافی، یکسان‌سازی متن و بررسی مقادیر خالی/ناقص | جلوگیری از خطای دسته‌بندی کالا در `DimProduct` و حفظ یکپارچگی توصیف محصولات |
| **تبدیل تاریخ (`InvoiceDate_dt`)** | تبدیل رشته متنی به `datetime` بدون خطا (`0` تاریخ نامعتبر) | امکان مرتب‌سازی دقیق، اتصال به `DimDate` و تحلیل سری‌زمانی در SQL و Power BI |
| **پرچم مرجوعی/ابطال (`IsCancelled`)** | `1` وقتی `Invoice` با `C` شروع شود یا `Quantity < 0` (`22,496` ردیف منفی) | حفظ اثر کاهنده مرجوعی‌ها در درآمد خالص بدون قاطی شدن با خریدهای عادی |
| **پرچم اصلاح بدهی (`IsBadDebtAdj`)** | `1` برای ردیف‌های با `Price < 0` (`5` ردیف) | جلوگیری از خراب شدن میانگین قیمت واحد و فرض‌های درآمدی در گزارش‌ها و مدل‌ها |
| **پرچم قیمت صفر (`IsZeroPrice`)** | `1` برای ردیف‌های با `Price == 0` (`6,014` ردیف) | جدا نگه داشتن نمونه‌ها، هدیه‌ها یا خطاهای ثبت از قیمت‌گذاری استاندارد کالا |
| **پرچم غیرکالا (`IsNonProduct`)** | `1` برای مواردی مثل `POST`, `BANK CHARGES`, `D`, `AMAZONFEE` | جلوگیری از ورود هزینه‌های جانبی و اصلاحی به فهرست کالاهای واقعی (`DimProduct`) و سبد خرید |
| **تمیزسازی کشور (`Country_Clean`)** | حذف فاصله‌های اضافه و یکسان‌سازی مقادیر مبهم (`Unspecified`: `752` ردیف) | جلوگیری از شکستن جوین‌ها یا ایجاد ردیف‌های تکراری در `DimGeography` هنگام بارگذاری SSIS |
| **محاسبه مبلغ خط (`LineTotal`)** | `Quantity * Price` در نقطه تحویل | ایجاد یک مبنای واحد بین پایتون، T-SQL، SSAS و Power BI تا فرمول‌ها متناقض نشوند |

### ۳. مشخصات فنی خروجی
- **فرمت فایل:** CSV (UTF-8 with BOM) — بسته‌بندی‌شده در `online_retail_II_ready.zip`
- **جداکننده:** کاما (`,`)
- **تعداد ستون‌ها:** ۱۶ ستون (۸ ستون اصلی + ۸ ستون مهندسی‌شده/پرچم)
- **بازه زمانی معتبر:** از `2009-12-01` تا `2011-12-09`
- **نرخ حفظ داده پس از حذف تکراری‌ها:** `96.78%`

### ۴. راهنمای سریع استفاده برای تحلیل و BI
- **درآمد کل و گزارش مالی جامع:** همه ردیف‌ها را لحاظ کن؛ برای فروش خالصِ کالا، `IsCancelled` و `IsBadDebtAdj` را آگاهانه مدیریت کن.
- **تحلیل کالا و سبد خرید:** روی `IsNonProduct = 0` فیلتر کن.
- **RFM، Cohort، Retention و Churn:** فقط `IsIdentifiedCustomer = 1` را وارد مدل کن.
- **بارگذاری در SQL Server (SSIS):** کل فایل را در `Staging` بنشان تا قابلیت ممیزی حفظ شود و در لایه Star Schema به ابعاد مناسب (`DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`) نگاشت بده.

---

## 🇬🇧 Data Preparation Report — Stage 1 (English)

### 1. Executive Summary
The raw **Online Retail II** dataset (two yearly sheets: 2009–2010 and 2010–2011, totaling `1,067,371` rows) was merged, cleaned, and enriched into a standardized dataset of **`1,033,036` rows** and **`16` columns**.

**Core Principle:** No records were dropped simply for being "unusual." Instead, full **auditability and transparency** were preserved by introducing **flag columns** that clearly separate financial reporting, product analysis, and customer behavioral modeling.

### 2. Summary of Actions & Rationale

| Action Taken | Key Details | Why We Did It |
| :--- | :--- | :--- |
| **Initial Merge & Standardization** | Combined both yearly sheets, standardized column names, and trimmed extra whitespace | Creates a unified pipeline schema and avoids loading errors in SQL Server |
| **Exact Duplicate Removal** | Removed `34,335` identical rows (`1,067,371` → `1,033,036`) | Prevents double-counting revenue, invoice totals, and noise in `Staging` and `Fact` tables |
| **No Synthetic Imputation for `Customer ID`** | `235,151` null rows (`22.76%`); invoice-matching test returned `0` matches | Null invoices are completely anonymous; assigning fake IDs inflates customer counts and distorts Cohort/Retention metrics |
| **Identified Customer Flag (`IsIdentifiedCustomer`)** | `1` = known customer (`797,885` rows), `0` = guest/anonymous (`235,151` rows) | Cleanly separates overall revenue reporting (all rows) from RFM, Churn, and Cohort modeling (`1` only) |
| **Description Cleaning & Missing Handling** | Trimmed whitespace, normalized text, and handled blank/missing descriptions | Prevents product categorization issues in `DimProduct` and maintains clean product labels |
| **Date Parsing (`InvoiceDate_dt`)** | Converted text string to `datetime` (`0` invalid dates) | Enables accurate sorting, `DimDate` joins, and time-series analysis in SQL Server and Power BI |
| **Cancellation / Return Flag (`IsCancelled`)** | `1` when `Invoice` starts with `C` or `Quantity < 0` (`22,496` negative rows) | Preserves the negative impact of returns for Net Revenue while keeping them separate from regular purchases |
| **Bad Debt Adjustment Flag (`IsBadDebtAdj`)** | `1` for rows with `Price < 0` (`5` rows) | Prevents accounting adjustments from skewing average unit price and revenue assumptions |
| **Zero Price Flag (`IsZeroPrice`)** | `1` for rows with `Price == 0` (`6,014` rows) | Isolates samples, gifts, or entry errors from standard product pricing |
| **Non-Product Flag (`IsNonProduct`)** | `1` for items like `POST`, `BANK CHARGES`, `D`, `AMAZONFEE` | Keeps ancillary fees and adjustments out of the core product catalog (`DimProduct`) and Market Basket analysis |
| **Country Standardization (`Country_Clean`)** | Trimmed whitespace and standardized ambiguous values (`Unspecified`: `752` rows) | Prevents broken joins or duplicate rows in `DimGeography` during SSIS loading |
| **Line Total Calculation (`LineTotal`)** | `Quantity * Price` computed at delivery | Establishes a single source of truth across Python, T-SQL, SSAS, and Power BI to prevent formula discrepancies |

### 3. Output Schema (16 Columns)

| # | Column Name | Type | Description / Logic |
| :-: | :--- | :--- | :--- |
| 1 | `Invoice` | string | Invoice number (`C` prefix indicates cancellation) |
| 2 | `StockCode` | string | Product / service code |
| 3 | `Description` | string | Cleaned product description |
| 4 | `Quantity` | int | Quantity per line (negative = return/adjustment) |
| 5 | `InvoiceDate` | string | Original timestamp string |
| 6 | `Price` | float | Unit price (can be negative for bad debt adj. or 0 for gifts/samples) |
| 7 | `Customer ID` | float / nullable | Original customer identifier (`NaN` for guests/anonymous) |
| 8 | `Country` | string | Original country name |
| 9 | `InvoiceDate_dt` | datetime | Parsed datetime of invoice |
| 10 | `IsIdentifiedCustomer` | int (0/1) | `1` if `Customer ID` is present, else `0` |
| 11 | `IsCancelled` | int (0/1) | `1` if `Invoice` starts with `C` or `Quantity < 0` |
| 12 | `IsBadDebtAdj` | int (0/1) | `1` if `Price < 0` |
| 13 | `IsZeroPrice` | int (0/1) | `1` if `Price == 0` |
| 14 | `IsNonProduct` | int (0/1) | `1` for `POST`, `BANK CHARGES`, `D`, `AMAZONFEE`, etc. |
| 15 | `Country_Clean` | string | Standardized country name (`Unspecified` when missing) |
| 16 | `LineTotal` | float | `Quantity * Price` |

### 4. Data Quality & Anomaly Metrics

| Metric | Count | Share / Note |
| :--- | ---: | :--- |
| Raw rows (before dedup) | 1,067,371 | Two sheets combined |
| Exact duplicates removed | 34,335 | 3.22% of raw rows |
| Final clean rows | 1,033,036 | 96.78% retained |
| Missing `Customer ID` | 235,151 | 22.76% — flagged via `IsIdentifiedCustomer = 0` |
| Negative quantity / cancelled | 22,496 | Flagged via `IsCancelled = 1` |
| Zero-price rows | 6,014 | Flagged via `IsZeroPrice = 1` |
| Negative price (bad debt adj.) | 5 | Flagged via `IsBadDebtAdj = 1` |
| Ambiguous country (`Unspecified`) | 752 | Standardized in `Country_Clean` |

### 5. Quick Usage Guide for Analytics & BI
- **Overall Revenue & Financial Reporting:** Include all rows; handle `IsCancelled` and `IsBadDebtAdj` explicitly when calculating Net Revenue.
- **Product & Market Basket Analysis:** Filter on `IsNonProduct = 0`.
- **RFM, Cohort, Retention & Churn Modeling:** Filter on `IsIdentifiedCustomer = 1`.
- **SQL Server Loading (SSIS):** Load the full CSV into `Staging` for auditability, then map to the appropriate Star Schema dimensions (`DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`).

---

## 👥 Team Contributions (Stage 1)

- **Arian:** Dataset ingestion, merging, deduplication, datetime parsing, flag engineering (`IsCancelled`, `IsBadDebtAdj`, `IsZeroPrice`, `IsNonProduct`, `IsIdentifiedCustomer`), `Country_Clean`, `LineTotal`, pipeline script, and base documentation.
- **Parnoosh:** Missing `Description` analysis & cleaning strategy, `Customer ID` recovery/matching logic evaluation (invoice matching → 0 matches, confirming the no-imputation flag strategy), and final Stage 1 documentation refinements.

---

## 🔜 Next Steps (Stage 2)
1. Database & Staging design in SQL Server (`Staging` table matching the 16-column CSV).
2. Star Schema modeling (`DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`, `FactSales`).
3. SSIS package / ETL load from `online_retail_II_stage_ready.csv` into SQL Server.
