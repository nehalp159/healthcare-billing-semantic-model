# Healthcare Admissions & Billing Semantic Model (Power BI)

A Power BI semantic model and report built on 50,000 synthetic hospital admissions (May 2019 – May 2024). It covers Power Query cleaning, a star schema, documented DAX measures, and dynamic row-level security (RLS), published and tested in the Power BI Service.

![Report overview](images/report-overview.png)

## Highlights

- **Data cleaning:** found 5,500 near-duplicate admissions (rows identical except for Age) that a standard exact-duplicate check missed (534). Without the fix, total billing would have been overstated by about 10%.
- **Star schema:** one fact table (Admissions), dimensions for Insurance, Condition and Date, and active plus inactive date relationships.
- **Partial-year handling:** data starts in May 2019 and ends on 7 May 2024. Year-over-year measures compare matching periods and return blank where the prior year is missing or incomplete.
- **Dynamic RLS:** one role, driven by a user-to-provider mapping table and `USERPRINCIPALNAME()`. Users see only their assigned insurance providers; unlisted users see nothing.

## Data

- **Source:** [Healthcare Dataset by prasad22 on Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset). The dataset is synthetic (randomly generated), so totals are unusually even across providers and conditions.
- The CSV is **not included** in this repository. Download it from Kaggle to run the model.

## Data preparation (Power Query)

| Step | Decision | Reason |
|---|---|---|
| Profiling | Ran on the full dataset, not the default first 1,000 rows | Problems beyond row 1,000 would stay hidden |
| Duplicates | Removed on all columns except Age: 55,500 → 50,000 rows | Copies differed only in Age; one admission has one age |
| Negative bills | Kept 108 rows (0.2%), assumed refunds or adjustments | Not confirmed with a data owner, so documented as an assumption |
| Room Number | Changed to text | A label, not a quantity |
| Billing Amount | Fixed decimal, rounded to 2 places | Avoids rounding errors in money totals |
| Name | Removed | Not unique, not needed, and personal data (minimum necessary) |
| Admission ID | Added an index column | The source had no unique row ID |
| Doctor, Hospital | Removed | About 40,000 unique values each, so grouping by them adds nothing |

## Data model

![Model view](images/model-view.png)

| Table | Type | Rows | Purpose |
|---|---|---|---|
| Admissions | Fact | 50,000 | One row per hospital admission |
| Insurance | Dimension | 5 | Filter by provider; target of the RLS rule |
| Condition | Dimension | 6 | Filter by medical condition |
| Date | Dimension (DAX calendar) | 2,192 | 1 Jan 2019 – 31 Dec 2024, marked as date table |
| _Measures | Measures table | – | Holds all measures |
| UserAccess | Security (hidden) | 4 | Maps demo emails to providers for dynamic RLS |

All relationships are one-to-many with single-direction filtering. Date links to Admissions twice: Date of Admission (active) and Discharge Date (inactive). UserAccess has no relationships; the RLS rule reads it directly.

## Measures

| Measure | What it does |
|---|---|
| Total Billing | Sum of billing amounts, including negative adjustments |
| Admission Count | Number of admissions (`COUNTROWS`) |
| % of Total Billing | Share of billing across insurance providers, using `ALL ( Insurance )` so other filters (year, condition) still apply |
| Emergency Billing | `CALCULATE` with Admission Type = Emergency |
| Billing YTD | Year-to-date billing (`TOTALYTD`) |
| Billing PY YTD | Same period one year earlier, capped at the last data date, blank for 2019 and 2020 |

```dax
Billing PY YTD =
VAR FirstDataYear =
    YEAR ( CALCULATE ( MIN ( Admissions[Date of Admission] ), REMOVEFILTERS () ) )
RETURN
    IF (
        MAX ( 'Date'[Year] ) - 1 <= FirstDataYear,
        BLANK (),
        CALCULATE (
            [Billing YTD],
            CALCULATETABLE (
                SAMEPERIODLASTYEAR ( 'Date'[Date] ),
                'Date'[On or Before Last Data Date] = TRUE
            )
        )
    )
```

## Row-level security

One dynamic role, **Provider Access**, filters the Insurance table. The filter flows to Admissions through the one-to-many relationship.

```dax
[Insurance Provider]
    IN CALCULATETABLE (
        VALUES ( UserAccess[Insurance Provider] ),
        UserAccess[Email] = USERPRINCIPALNAME ()
    )
```

**Tested in Power BI Desktop ("View as"):**

| User | Result |
|---|---|
| aetna.analyst@demo.com | Aetna only, 100% share |
| regional.lead@demo.com | Aetna 49.4%, Medicare 50.6% |
| someone@demo.com (not in table) | Nothing shown (deny by default) |

**Tested in the Power BI Service ("Test as role"):** my own account, mapped to Medicare, saw only Medicare ($257.74M, 10,058 admissions). That mapping is removed from this public copy.

![RLS test in the Power BI Service](images/rls-test-as-role.png)

## Power BI Service

Published to a shared workspace and packaged as an app. Explored workspace roles (RLS applies to Viewers, not Admins, Members or Contributors), app audiences, direct sharing, endorsement (Promoted), and refresh settings.

## Limitations

- RLS in the Service was tested with one account only; the trial tenant had no admin rights to create a second user.
- The source is a local CSV, so scheduled refresh in the Service would need a gateway or a cloud location such as OneDrive.
- Not built: a measure using the inactive Discharge Date relationship (`USERELATIONSHIP`).

## How to open

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Download the CSV from Kaggle (link above).
3. Open `Hospital_Billing_Overview_public.pbip`.
4. Point the source to your CSV: **Home → Transform data → Data source settings → Change Source**, then refresh.

## Repository structure

```
Hospital_Billing_Overview_public.pbip      Project file (open this)
Hospital_Billing_Overview_public.SemanticModel/
    definition/tables/*.tmdl                Tables, columns, measures (TMDL)
    definition/relationships.tmdl           Relationships
    definition/roles/Provider Access.tmdl   RLS role
Hospital_Billing_Overview_public.Report/    Report pages and visuals
images/                                     Screenshots
```

## Tools

Power BI Desktop, Power Query (M), DAX, Power BI Service, TMDL / Power BI Project (.pbip) format.
