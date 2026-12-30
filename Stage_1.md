<div dir="rtl" align="right">

# گزارش آماده‌سازی داده — استیج اول (Stage 1)

**فایل خروجی:** `online_retail_II_stage_ready.csv`  
**تعداد رکوردهای نهایی:** `1,033,036` ردیف | **تعداد ستون‌ها:** `16` ستون  
**بازه زمانی معتبر:** `2009-12-01` تا `2011-12-09`


---

## خلاصه اقدامات و دلیل هر کدام

| اقدام انجام‌شده | جزئیات کلیدی | چرا این کار را کردیم؟ |
| :--- | :--- | :--- |
| **حذف تکراری‌های کامل** | حذف `34,335` ردیف کاملاً یکسان (از `1,067,371` به `1,033,036`) | جلوگیری از دوباره‌شماری فروش، تعداد فاکتورها و نویز در `Staging` و `Fact`. |
| **عدم Imputation مصنوعی برای `Customer ID`** | `235,151` ردیف نال (`22.76%`)؛ تست تطبیق با `Invoice` نتیجه `0` داد | چون فاکتورهای خالی کلاً ناشناس‌اند؛ ساختن ID جعلی، تعداد مشتری را متورم و نرخ بازگشت/Cohort را خراب می‌کند. |
| **پرچم مشتریِ شناخته‌شده (`IsIdentifiedCustomer`)** | `1` = مشتری واقعی، `0` = مهمان/ناشناس | تفکیک تمیز بین گزارش کل فروش (همه ردیف‌ها) و تحلیل‌های RFM، Churn و Cohort (فقط `1`). |
| **تبدیل تاریخ (`InvoiceDate_dt`)** | تبدیل رشته متنی به `datetime` بدون خطا (`0` نامعتبر) | امکان مرتب‌سازی دقیق، اتصال به `DimDate` و تحلیل زمانی در SQL و Power BI. |
| **پرچم مرجوعی/ابطال (`IsCancelled`)** | `1` وقتی `Invoice` با `C` شروع شود یا `Quantity < 0` (`22,496` ردیف منفی) | حفظ اثر کاهنده مرجوعی‌ها در درآمد خالص بدون قاطی شدن با خریدهای عادی. |
| **پرچم اصلاح بدهی (`IsBadDebtAdj`)** | `1` برای ردیف‌های با `Price < 0` (`5` ردیف) | جلوگیری از خراب شدن میانگین قیمت واحد و فرض‌های درآمدی در گزارش‌ها و مدل‌ها. |
| **پرچم قیمت صفر (`IsZeroPrice`)** | `1` برای ردیف‌های با `Price == 0` (`6,014` ردیف) | جدا نگه داشتن نمونه‌ها، هدیه‌ها یا خطاهای ثبت از قیمت‌گذاری استاندارد کالا. |
| **پرچم غیرکالا (`IsNonProduct`)** | `1` برای مواردی مثل `POST`، `BANK CHARGES`، `D`، `AMAZONFEE` | جلوگیری از ورود هزینه‌های جانبی و اصلاحی به فهرست کالاهای واقعی (`DimProduct`) و سبد خرید. |
| **تمیزسازی کشور (`Country_Clean`)** | حذف فاصله‌های اضافه و یکسان‌سازی مقادیر مبهم (`Unspecified`: `752` ردیف) | جلوگیری از شکستن جوین‌ها یا ایجاد ردیف‌های تکراری در `DimGeography` هنگام بارگذاری SSIS. |
| **محاسبه مبلغ خط (`LineTotal`)** | `Quantity * Price` در نقطه تحویل | ایجاد یک مبنای واحد بین پایتون، T-SQL، SSAS و Power BI تا فرمول‌ها متناقض نشوند. |

---

## راهنمای سریع استفاده برای تحلیل و BI

* **درآمد کل و گزارش مالی جامع:** همه ردیف‌ها را لحاظ کن؛ برای فروش خالصِ کالا، `IsCancelled` و `IsBadDebtAdj` را آگاهانه مدیریت کن.
* **تحلیل کالا و سبد خرید:** روی `IsNonProduct = 0` فیلتر کن.
* **RFM، Cohort، Retention و Churn:** فقط `IsIdentifiedCustomer = 1` را وارد مدل کن.
* **بارگذاری در SQL Server (SSIS):** کل فایل را در `Staging` بنشان تا قابلیت ممیزی حفظ شود و در لایه Star Schema به ابعاد مناسب (`DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`) نگاشت بده.

</div>

---
---
---


# Data Preparation Report — Stage 1

**Output File:** `online_retail_II_stage_ready.csv`  
**Final Record Count:** `1,033,036` rows | **Columns:** `16`  
**Valid Date Range:** `2009-12-01` to `2011-12-09`

---

## Core Principle

No records were dropped simply for being "unusual." Instead, we preserved full **auditability and transparency** by introducing **flag columns** that clearly separate financial reporting, product analysis, and customer behavioral modeling.

---

## Summary of Actions & Rationale

| Action Taken | Key Details | Why We Did It |
| :--- | :--- | :--- |
| **Exact Duplicate Removal** | Removed `34,335` identical rows (`1,067,371` → `1,033,036`) | Prevents double-counting revenue, invoice totals, and noise in `Staging` and `Fact` tables. |
| **No Synthetic Imputation for `Customer ID`** | `235,151` null rows (`22.76%`); invoice-matching returned `0` matches | Null invoices are completely anonymous; assigning fake IDs inflates customer counts and distorts Cohort/Retention metrics. |
| **Identified Customer Flag (`IsIdentifiedCustomer`)** | `1` = known customer, `0` = guest/anonymous | Cleanly separates overall revenue reporting (all rows) from RFM, Churn, and Cohort modeling (`1` only). |
| **Date Parsing (`InvoiceDate_dt`)** | Converted text string to `datetime` (`0` invalid dates) | Enables accurate sorting, `DimDate` joins, and time-series analysis in SQL Server and Power BI. |
| **Cancellation / Return Flag (`IsCancelled`)** | `1` when `Invoice` starts with `C` or `Quantity < 0` (`22,496` negative rows) | Preserves the negative impact of returns for Net Revenue while keeping them separate from regular purchases. |
| **Bad Debt Adjustment Flag (`IsBadDebtAdj`)** | `1` for rows with `Price < 0` (`5` rows) | Prevents accounting adjustments from skewing average unit price and revenue assumptions. |
| **Zero Price Flag (`IsZeroPrice`)** | `1` for rows with `Price == 0` (`6,014` rows) | Isolates samples, gifts, or entry errors from standard product pricing. |
| **Non-Product Flag (`IsNonProduct`)** | `1` for items like `POST`, `BANK CHARGES`, `D`, `AMAZONFEE` | Keeps ancillary fees and adjustments out of the core product catalog (`DimProduct`) and Market Basket analysis. |
| **Country Standardization (`Country_Clean`)** | Trimmed whitespace and standardized ambiguous values (`Unspecified`: `752` rows) | Prevents broken joins or duplicate rows in `DimGeography` during SSIS loading. |
| **Line Total Calculation (`LineTotal`)** | `Quantity * Price` computed at delivery | Establishes a single source of truth across Python, T-SQL, SSAS, and Power BI to prevent formula discrepancies. |

---

## Quick Usage Guide for Analytics & BI

* **Overall Revenue & Financial Reporting:** Include all rows; handle `IsCancelled` and `IsBadDebtAdj` explicitly when calculating Net Revenue.
* **Product & Market Basket Analysis:** Filter on `IsNonProduct = 0`.
* **RFM, Cohort, Retention & Churn Modeling:** Filter on `IsIdentifiedCustomer = 1`.
* **SQL Server Loading (SSIS):** Load the full CSV into `Staging` for auditability, then map to the appropriate Star Schema dimensions (`DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`).
