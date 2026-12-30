
# Online Retail II Project

Collaborative end-to-end data analysis and Business Intelligence (BI) project based on the **Online Retail II** dataset.

---

## 📦 Dataset

The raw and processed dataset files are **not stored directly in this repository** due to their size.

- **Original Dataset (UCI):** https://drive.google.com/file/d/1TjF25hZ3G4UC3CnBWzlBApJ1cvhvG141/view?usp=sharing
- **Prepared Dataset (`online_retail_II_ready.zip`):** (https://drive.google.com/file/d/1eSpG1Gh7B0ON36H875zOKzNTOCeTflCM/view?usp=sharing)

> ⚠️ **Important:** Do **not** upload `.zip`, `.csv`, `.bak`, or other large dataset files directly to this repository. Keep them on Google Drive (or GitHub Releases) and reference them here.

---

## 📁 Repository Structure

```text
.
├── README.md
├── .gitignore
├── Stage_1.md                       # Stage 1 documentation (Persian & English)
└── Stage_1_Data_Preparation.ipynb   # Stage 1 Python notebook (cleaning & feature engineering)
```

---

## 🚀 How to Run Stage 1

1. Download `online_retail_II_ready.zip` from the link above (or obtain `online_retail_II.csv` from the UCI repository).
2. Extract the CSV file and place `online_retail_II.csv` next to `Stage_1_Data_Preparation.ipynb`.
3. Install the required dependency:
   ```bash
   pip install pandas
   ```
4. Open `Stage_1_Data_Preparation.ipynb` and run all cells.
5. The cleaned output file `online_retail_II_ready.csv` will be generated in the same directory.

---

## 📊 Project Stages

### ✅ Stage 1 — Data Preparation & Cleaning
- Exact duplicate removal (`1,067,371` → `1,033,036` rows; `34,335` removed)
- Missing value analysis (`Customer ID`, `Description`) preserving all rows via flags
- Datetime parsing (`InvoiceDate_dt`) with zero invalid dates
- Feature engineering: `IsIdentifiedCustomer`, `IsCancelled`, `IsBadDebtAdj`, `IsZeroPrice`, `IsNonProduct`, `Country_Clean`, `LineTotal` (16 columns total)
- **Documentation:** [`Stage_1.md`](./Stage_1.md)
- **Notebook:** [`Stage_1_Data_Preparation.ipynb`](./Stage_1_Data_Preparation.ipynb)

### 🔜 Stage 2 — Database & Star Schema (Upcoming)
- SQL Server `Staging` table & SSIS ETL load
- Star Schema design: `DimCustomer`, `DimProduct`, `DimGeography`, `DimDate`, `FactSales`
- Data validation and reconciliation queries

---

## 👥 Team & Contributions

- **Arian:** Dataset ingestion, deduplication, datetime parsing, feature/flag engineering, `Country_Clean`, `LineTotal`, pipeline notebook, and repository setup.
- **Parnoosh:** Missing `Description` analysis & cleaning strategy, `Customer ID` recovery/matching logic evaluation, and Stage 1 documentation refinements.

---

## 🤝 Contribution Rules

- This repository is **public** for viewing and learning.
- Direct pushes to `main` are protected; changes must be submitted via a **new branch + Pull Request (PR)**.
- Only **Arian** and **Parnoosh** are collaborators with write access. External PRs will be closed.
