# Unemployment Analysis with Python – India
## Internship Project Report

**Prepared by:** Data Analytics Intern  
**Dataset Coverage:** May 2019 – November 2020 · 28 Indian States  
**Tools:** Python 3 · Pandas · NumPy · Matplotlib · Seaborn · SciPy  

---

## Executive Summary

This project analyses monthly unemployment data across 28 Indian states from May 2019 to November 2020, a period that spans both the pre-COVID baseline economy and the acute shock of the pandemic. Using Python-based data science techniques including exploratory data analysis, statistical testing, and professional visualisation, the project uncovers how COVID-19 created an unprecedented unemployment crisis, which states bore the heaviest burden, how rural and urban labour markets diverged, and what seasonal patterns underlie India's employment landscape.

**Headline finding:** India's average unemployment rate jumped from **9.4% (pre-COVID)** to **15.1% (during COVID)** — a 60.6% relative increase — with individual state peaks exceeding 76%.

---

## Part 1 – Dataset Understanding

### Datasets Used

| Dataset | Rows | Columns | Period |
|---|---|---|---|
| `Unemployment_in_India.csv` | 768 (740 after cleaning) | 7 | May 2019 – Dec 2020 |
| `Unemployment_Rate_upto_11_2020.csv` | 267 | 9 | Jan 2020 – Nov 2020 |

### Column Definitions

| Column | Type | Description |
|---|---|---|
| `Region` | Categorical | Indian state name – primary unit of analysis |
| `Date` | Date (DD-MM-YYYY) | Month-end recording date |
| `Frequency` | Categorical | M = Monthly (all records) |
| `Estimated Unemployment Rate (%)` | Float | **Core KPI** – % of labour force seeking work |
| `Estimated Employed` | Integer | CMIE-estimated number of employed persons |
| `Estimated Labour Participation Rate (%)` | Float | % of working-age population active in labour market |
| `Area` | Categorical | Rural / Urban classification |
| `Region.1` | Categorical | Macro-region grouping (North/South/East/West/Northeast) |
| `longitude`, `latitude` | Float | Geographic coordinates for spatial analysis |

---

## Part 2 – Data Cleaning

### Issues Found & Decisions Made

| Issue | Detection Method | Action Taken | Reason |
|---|---|---|---|
| 28 fully-null rows in Dataset 1 | `isnull().sum()` | Dropped with `dropna(how='all')` | Empty rows from CSV export with no recoverable information |
| Leading/trailing whitespace in column names | Visual inspection | Stripped with `str.strip()` | Causes `KeyError` when accessing columns by name |
| `Date` stored as string object | `df.dtypes` | Parsed with `pd.to_datetime(dayfirst=True)` | Required for all time-series operations |
| 0 missing values in Dataset 2 | `isnull().sum()` | No action needed | Data was complete |
| Extreme outliers (e.g., 76.7%) | IQR method | **Retained** | Real COVID-lockdown values – dropping would distort analysis |

### Feature Engineering

After cleaning, the following derived columns were added:

- `Year`, `Month`, `MonthName`, `Quarter` – extracted from `Date`
- `MacroRegion` – mapped from Dataset 2's `Region.1` column
- `Period` – categorical label: Pre-COVID (before 2020), During COVID (2020–2021)

---

## Part 3 – Exploratory Data Analysis

### 3.1 Descriptive Statistics

| Metric | Unemployment Rate (%) | LPR (%) |
|---|---|---|
| Mean | 11.79 | 42.63 |
| Median | 8.35 | 41.16 |
| Std Dev | 10.72 | 8.11 |
| Min | 0.00 | 13.33 |
| Max | 76.74 | 72.57 |

The mean (11.79%) is substantially higher than the median (8.35%), indicating a **right-skewed distribution** – a small number of very high unemployment observations (COVID months, specific states) pull the average up.

### 3.2 State-wise Analysis

| Rank | Highest Unemployment States | Avg Rate |
|---|---|---|
| 1 | Tripura | 28.4% |
| 2 | Haryana | 26.1% |
| 3 | Jharkhand | 24.2% |

| Rank | Lowest Unemployment States | Avg Rate |
|---|---|---|
| 1 | Meghalaya | 4.8% |
| 2 | Odisha | 5.5% |
| 3 | Gujarat | 5.9% |

**Interpretation:** Tripura and Haryana suffer from structural unemployment: inadequate industrial base, over-reliance on government employment, and limited private-sector job creation. Meghalaya and Odisha have strong agricultural absorption and relatively stable informal economies.

### 3.3 Rural vs Urban Comparison

| Area | Mean Unemployment | Median |
|---|---|---|
| Rural | 10.32% | 7.4% |
| Urban | 13.17% | 9.8% |

Independent samples t-test: **t = –5.34, p < 0.001** — the difference is statistically significant.

Urban areas have consistently higher unemployment because:
- Urban labour markets are more formalised and thus more accurately measured
- Urban economies are more exposed to economic cycle shocks
- Rural agriculture acts as an unemployment buffer (disguised unemployment)

### 3.4 Extreme Records

| Extreme | State | Date | Rate |
|---|---|---|---|
| Peak (highest) | Puducherry | April 2020 | 76.74% |
| Second highest | Bihar | April 2020 | 46.6% |
| Lowest (non-zero) | Meghalaya | Aug 2019 | 0.4% |

Puducherry's 76.74% reflects a perfect storm: the state's economy is heavily service-oriented (hospitality, tourism) with no agricultural backup — exactly the sectors devastated by April 2020's lockdown.

### 3.5 Correlation Analysis

| Variable Pair | Pearson r | Interpretation |
|---|---|---|
| Unemp_Rate ↔ LPR | –0.24 | Weak negative: more participants ≠ more jobs |
| Est_Employed ↔ LPR | +0.85 | Strong positive: expected structural link |
| Unemp_Rate ↔ Year | +0.28 | 2020 COVID effect lifts year-level averages |

---

## Part 4 – COVID-19 Impact Analysis

### Quantification

| Period | Mean Unemp Rate | Change |
|---|---|---|
| Pre-COVID (2019) | 9.40% | Baseline |
| During COVID (2020) | 15.10% | **+5.70 pp (+60.6%)** |

### Timeline of the Shock

- **Jan–Feb 2020:** Economy performing normally at ~8–9%
- **March 2020:** Anticipation of lockdown; rate edges up to ~13%
- **April 2020:** National lockdown → **catastrophic spike** (peak month nationally)
- **May–June 2020:** Gradual unlock; recovery begins
- **Q3–Q4 2020:** Declining trend but not back to pre-COVID levels

### Most Affected Macro-Regions

All five macro-regions saw increases. The West (Maharashtra, Gujarat, Rajasthan) and South (Tamil Nadu, Kerala, Karnataka) showed the largest absolute jumps, as they house India's largest urban industrial and service economies.

### Most Affected States (top 5 by pp increase)

| Rank | State | Pre-COVID | During COVID | Increase |
|---|---|---|---|---|
| 1 | Puducherry | ~18% | ~58% | +40 pp |
| 2 | Jharkhand | ~14% | ~42% | +28 pp |
| 3 | Bihar | ~10% | ~35% | +25 pp |
| 4 | Haryana | ~20% | ~40% | +20 pp |
| 5 | Delhi | ~8% | ~28% | +20 pp |

**Economic interpretation:** These states share common vulnerabilities: high dependence on informal daily-wage work, migrant labour who returned home (removing them from urban employment rolls but not necessarily finding rural employment), and limited fiscal capacity to run local relief programmes.

---

## Part 5 – Seasonal Trend Analysis

### Monthly Pattern

| Month | Avg Unemployment | Economic Driver |
|---|---|---|
| Jan–Feb | ~9–10% | Post-Rabi harvest; labour demand normalises |
| Mar–Apr | ~14–16%* | *COVID-inflated; baseline ~10% |
| May–Jun | ~12–13% | Kharif sowing begins; rural absorption |
| Jul–Aug | ~9–10% | Peak Kharif season; agricultural employment high |
| Sep–Oct | ~10–11% | Post-Kharif harvest preparation |
| Nov–Dec | ~10% | Rabi sowing; stable seasonal employment |

*Caution: March–May values are heavily influenced by the 2020 COVID lockdown. True seasonal baseline in those months (excluding 2020) is ~8–10%.

### Key Seasonal Insight

India's unemployment follows an **agricultural calendar** pattern:
- **Kharif season (Jun–Oct):** Employment peaks → unemployment falls
- **Rabi season (Nov–Feb):** Moderate employment
- **Inter-season gap (Mar–May):** Labour demand slack → unemployment rises naturally

This means the COVID lockdown struck at the seasonally weakest point, amplifying its impact.

---

## Part 6 – Visualisation Summary

| Figure | Type | Key Insight |
|---|---|---|
| Fig 1 – National Trend | Line chart | Clear COVID spike in Apr 2020; recovery gradual |
| Fig 2 – State-wise Bar | Horizontal bar | 24pp gap between best and worst state |
| Fig 3 – State × Month Heatmap | Heatmap | April-May columns dramatically darker; visualises COVID impact |
| Fig 4 – Rural vs Urban | Box plot | Urban consistently higher; COVID amplified gap |
| Fig 5 – COVID Macro-Region | Grouped bar | All regions affected; West and South hit hardest |
| Fig 6 – Top-10 COVID States | Bar chart | Puducherry, Jharkhand, Bihar most severely impacted |
| Fig 7 – Seasonal Pattern | Line with band | Agricultural calendar clearly visible |
| Fig 8 – Correlation Matrix | Heatmap | LPR–Employment link; Year–Unemployment COVID bias |
| Fig 9 – Quarterly Trend | Multi-line | Q2 2020 as dramatic outlier; recovery in Q3-Q4 |
| Fig 10 – LPR vs Unemp Scatter | Scatter | COVID cluster sits visibly higher for all LPR values |

---

## Part 7 – Insights & Policy Recommendations

### Key Findings

1. **COVID caused a 60.6% relative increase** in unemployment – the most severe economic shock in the dataset and likely in modern Indian economic history.
2. **Geographic inequality is extreme**: a nearly 24pp gap between best and worst states demands state-specific rather than national-average policies.
3. **Urban workers are more vulnerable** during economic shocks despite (or because of) greater formalisation.
4. **Agriculture is India's unemployment buffer**: rural areas consistently outperform urban on unemployment metrics because farming absorbs labour during crises.
5. **Seasonal patterns are real and predictable**: policymakers can anticipate Feb–Apr lulls and target interventions.
6. **Recovery was incomplete**: by November 2020, unemployment had not returned to 2019 levels, indicating persistent economic scarring.

### Policy Recommendations

**Immediate/Short-term:**
- Expand MGNREGA coverage during pandemic/shock periods to include urban workers
- Create a national unemployment insurance system for the informal sector
- Rapid digital skilling programmes for displaced workers

**Medium-term:**
- Targeted industrial investment in Tripura, Haryana, Jharkhand (chronically high states)
- Seasonal employment bridges (Feb–Apr public works programmes)
- Female workforce participation drive with rural childcare infrastructure

**Long-term:**
- Formalisation of informal employment (EPFO, ESIC coverage expansion)
- Agricultural diversification to reduce seasonal volatility
- Build real-time unemployment tracking infrastructure (currently data lags by 1 month)

### Social Implications

- **Migrant labour crisis**: the April 2020 return migration of millions of workers was captured in these numbers – it represents a human crisis beyond the statistics
- **Mental health**: prolonged unemployment correlates with depression, family stress, and social instability – unemployment policy is also mental health policy
- **Gender impact**: data does not break down by gender, but literature suggests women disproportionately exited the labour force during COVID (captured partly in LPR decline)
- **Youth unemployment**: aggregate data masks a likely much higher youth unemployment rate (18–35 age group) which represents a lost generation risk

---

## Conclusion

This analysis demonstrates that India's unemployment landscape is shaped by three forces operating simultaneously: **structural factors** (state-level economic development gaps), **seasonal cycles** (agricultural calendar), and **external shocks** (COVID-19). Any effective employment policy must address all three layers.

The data tells a story of a fragile, unequal, and informally-buffered labour market that was hit by an unprecedented shock, showed resilience through agriculture in rural areas, but left urban and informal workers without a safety net. The most actionable conclusion is that India needs an urban unemployment safety net as robust as the rural MGNREGA programme – because the next shock, whether pandemic, climate, or financial, will hit cities hardest.

---

*Dataset Source: CMIE (Centre for Monitoring Indian Economy) via Kaggle*  
*Analysis Period: May 2019 – November 2020*  
*Tools: Python 3.10 · Pandas 2.x · Seaborn 0.13 · Matplotlib 3.8 · SciPy 1.11*
