# Food Swamps: a Microsoft Fabric + Power BI POC

A proof of concept that takes public health and food data end to end in Microsoft Fabric (Lakehouse, PySpark notebooks, MLflow) and presents it in a Power BI Direct Lake report. It asks one question: **do places with more junk-food outlets than healthy food stores have more obesity and diabetes?** The question is tested at three levels: US counties, countries of the world, and Indian districts.

📊 **Walkthrough deck:** [docs/Food-Swamps-how-it-was-built.pdf](docs/Food-Swamps-how-it-was-built.pdf) (a plain-language explanation of every step, with the code)

## Key findings

| | Finding |
|---|---|
| 🇺🇸 US counties | Adult obesity rises from **30% to 36%**, going from the least to the most "swampy" quartile. Income and food assistance (SNAP) explain more than the mix of stores does. |
| 🌍 Countries | About **37 teaspoons** of sugar are supplied per American per day, roughly 6× WHO's 6-teaspoon limit. Across countries, more sugar goes with more adult obesity. |
| 🇮🇳 India districts | Women overweight or obese: about **1 in 5** in a typical district, but **1 in 2** in 13 hotspot districts. |

These are associations, not proof of cause.

## The report

The Power BI report tells the story in five pages. Full PDF: [docs/rpt_food_swamps.pdf](docs/rpt_food_swamps.pdf)

| Start here | 1. US Food Swamps |
|---|---|
| ![Cover page](docs/screenshots/05-report-start-here.jpg) | ![US Food Swamps page](docs/screenshots/06-report-us-food-swamps.jpg) |
| **2. World Sugar** | **3. India Districts** |
| ![World Sugar page](docs/screenshots/07-report-world-sugar.jpg) | ![India Districts page](docs/screenshots/08-report-india-districts.jpg) |
| **4. What it means** | |
| ![Conclusion page](docs/screenshots/09-report-what-it-means.jpg) | |

## Which sources make which tables

```mermaid
flowchart LR
  subgraph Sources
    A[USDA ERS<br/>Food Environment Atlas]
    B[CDC PLACES 2025<br/>county data]
    C[FAOSTAT<br/>Food Balance Sheets]
    D[WHO GHO API<br/>NCD_BMI_30A]
    E[NFHS-5 district<br/>factsheets CSV]
  end
  subgraph Bronze
    A1[bronze_food_atlas]
    B1[bronze_cdc_places]
  end
  subgraph Gold
    G1[gold_county]
    G2[gold_county_model]
    G3[gold_country_year]
    G4[gold_india_district]
  end
  A -->|nb_bronze_food_atlas| A1
  B -->|Bronze load| B1
  A1 -->|nb_gold_county| G1
  B1 -->|nb_gold_county| G1
  G1 -->|nb_model_beat_the_odds| G2
  C -->|nb_gold_world| G3
  D -->|nb_gold_world| G3
  E -->|nb_gold_india| G4
```

| Source | Notebook | Table(s) it feeds | Grain (one row per…) |
|---|---|---|---|
| USDA ERS Food Environment Atlas (zip of CSVs) | `nb_bronze_food_atlas` | `bronze_food_atlas` → `gold_county` | county × indicator (Bronze); county (Gold) |
| CDC PLACES 2025, county release | Bronze load, then `nb_gold_county` | `bronze_cdc_places` → `gold_county` | county |
| Both of the above, plus a gradient-boosting model | `nb_model_beat_the_odds` | `gold_county_model` | county |
| FAOSTAT Food Balance Sheets (sugar & sweeteners, kcal/person/day) | `nb_gold_world` | `gold_country_year` | country × year |
| WHO GHO API, adult obesity (BMI ≥ 30) | `nb_gold_world` | `gold_country_year` | country × year |
| NFHS-5 district factsheets (IIPS, 2019-21), community CSV | `nb_gold_india` | `gold_india_district` | district |

## Table model

The semantic model `sm_foodswamp` runs in **Direct Lake** mode on the four Gold tables. It has a single relationship.

```mermaid
erDiagram
  gold_county ||--|| gold_county_model : "fips"
  gold_county {
    string fips PK "5-digit county code"
    string state
    string county
    float adult_pop
    float obesity_pct
    float diabetes_pct
    float high_bp_pct
    float inactive_pct
    float fast_food
    float convenience
    float grocery
    float supercenters
    float farmers_markets
    float swamp_score
    string swamp_quartile "Q1 least to Q4 most swampy"
    bool used_older_store_counts "flag: 2016 count used"
    bool supercenter_blank_as_zero "flag"
  }
  gold_county_model {
    string fips PK
    float predicted_obesity
    float beat_the_odds "actual minus predicted"
  }
  gold_country_year {
    string iso3 PK
    int year PK
    string country
    float sugar_kcal_per_day
    float sugar_tsp_per_day "kcal / 16"
    float obesity_pct
    float times_over_who_6_tsp
  }
  gold_india_district {
    string State PK
    string District PK
    string DT_CEN_CD
    float women_overweight_obese_pct
    float women_high_blood_sugar_pct
    float men_high_blood_sugar_pct
  }
```

`gold_country_year` and `gold_india_district` stand on their own, because each report page uses only one geography.

**Measures (DAX)**

| Table | Measures |
|---|---|
| `gold_county` | Counties · Adult Obesity (%) · Adult Diabetes (%) (both weighted by adult population) · Avg Food Swamp Score |
| `gold_county_model` | Avg Beat the Odds |
| `gold_country_year` | Sugar (tsp per day) · Times Over WHO 6 tsp · Country Obesity (%) |
| `gold_india_district` | India Districts · Women Overweight or Obese (%) · Women High Blood Sugar (%) · Men High Blood Sugar (%) |

## Under the hood in Microsoft Fabric

**Workspace:** one lakehouse, five notebooks, an MLflow experiment, the semantic model and the report.

![Fabric workspace items](docs/screenshots/01-workspace.jpg)

**Lakehouse:** Bronze tables keep the raw downloads, and Gold tables are joined and ready for reporting. Shown here is `gold_county`, one row per US county.

![Lakehouse table preview](docs/screenshots/02-lakehouse-gold-county.jpg)

**Notebook:** `nb_gold_county` builds the Food Swamp Score, joins it to CDC health data on the county FIPS code and saves the Gold table.

![PySpark notebook](docs/screenshots/03-notebook-gold-county.jpg)

**Semantic model:** a Direct Lake model reads the four Gold tables directly from OneLake. `gold_county` and `gold_county_model` are linked on `fips`.

![Semantic model diagram](docs/screenshots/04-semantic-model.jpg)

## Architecture (medallion)

```
Public sources ──► Bronze (raw files/tables) ──► Gold (joined tables) ──► Semantic model (Direct Lake) ──► Power BI report
                                                    │
                                                    └──► ML model (scikit-learn + MLflow) ──► gold_county_model
```

**Food Swamp Score** = (fast-food outlets + convenience stores) ÷ (grocery stores + supercenters + farmers' markets)

## Tech stack

- **Microsoft Fabric**: Lakehouse, notebooks, F2 capacity
- **PySpark + pandas**: download, clean and join the data
- **scikit-learn + MLflow**: a gradient-boosting model (R² ≈ 0.60) and run tracking
- **Power BI**: a Direct Lake semantic model, DAX measures and a 3-page report

## Data sources (all free and public)

| Source | Used for |
|---|---|
| [USDA ERS Food Environment Atlas](https://www.ers.usda.gov/data-products/food-environment-atlas/) | Store counts per US county |
| [CDC PLACES](https://www.cdc.gov/places/) (2025 county release) | Adult obesity, diabetes, high blood pressure, physical inactivity |
| [FAOSTAT Food Balance Sheets](https://www.fao.org/faostat/en/#data/FBS) | Sugar supply (kcal per person per day) |
| [WHO GHO API](https://ghoapi.azureedge.net/api/NCD_BMI_30A), indicator NCD_BMI_30A | Adult obesity by country |
| NFHS-5 district factsheets (IIPS, 2019-21), via a [community CSV](https://github.com/SaiSiddhardhaKalla/NFHS) | Indian district health indicators |

## Repository layout

```
food-swamps/
├─ README.md
├─ notebooks/          # Fabric notebooks (exported)
├─ semantic-model/     # sm_foodswamp (TMDL)
├─ report/             # rpt_food_swamps definition
├─ docs/
│   ├─ Food-Swamps-how-it-was-built.pdf / .pptx   # walkthrough deck
│   ├─ rpt_food_swamps.pdf                        # exported report
│   ├─ rpt_food_swamps.pbix                       # report file (live connection, no data)
│   └─ screenshots/                               # images used in this README
```

## How to reproduce

1. Create a Fabric workspace and a lakehouse named `lh_foodswamp`.
2. Import the notebooks and attach them to the lakehouse.
3. Run them in this order: `nb_bronze_food_atlas` → `nb_gold_county` → `nb_gold_world` → `nb_gold_india` → `nb_model_beat_the_odds`.
4. Open `sm_foodswamp` and the report `rpt_food_swamps`.

The data itself is not stored in this repo, because the notebooks download it again. To keep costs low, pause the Fabric capacity whenever it isn't in use (an F2 costs about US$0.36 per hour while running).

## Author

Shreyal Shah
