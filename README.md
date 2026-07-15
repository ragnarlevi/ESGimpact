# ESGimpact

Data repository for the paper:

> **ESG Disclosure Scores and Firm Value: Sectoral and Regional Heterogeneity Across Developed Markets**

The study examines the association between Bloomberg ESG disclosure scores and firm value (Tobin's Q) across three developed markets and eleven sectors, combining significance testing with cross-validation.

## Data

`esg_data.csv` contains 7,812 firm-year observations covering constituents of three equity indices from December 2015 to December 2022:

| Market code | Index | Observations |
|---|---|---|
| `SPX` | S&P 500 (U.S.) | 2,436 |
| `SXXP` | EURO STOXX 600 (Europe) | 3,493 |
| `APACD` | Bloomberg APAC Developed Markets Large & Mid Cap Index (Asia-Pacific) | 1,883 |

Observations are annual. ESG scores are reported by Bloomberg once per year, and control variables are taken from the same month as the ESG reporting date; Tobin's Q is the fourth-quarter value.

### Columns

| Column | Description |
|---|---|
| `date` | Reporting date (year-end) |
| `security` | Bloomberg security identifier |
| `BI001` | Sector, Bloomberg Industry Classification Standard (BICS) |
| `TOBIN_Q_RATIO` | Tobin's Q, the dependent variable |
| `ESG_SCORE` | Bloomberg aggregate ESG disclosure score (0 to 10) |
| `ENVIRONMENTAL_SCORE` | Environmental pillar score (0 to 10) |
| `SOCIAL_SCORE` | Social pillar score (0 to 10) |
| `GOVERNANCE_SCORE` | Governance pillar score (0 to 10) |
| `CASH_TO_TOT_ASSET` | Cash to total assets |
| `TAX_EFFICIENCY` | Tax efficiency |
| `PROF_MARGIN` | Profit margin |
| `CASH_FLOW_PER_SH` | Cash flow per share |
| `TOT_DEBT_TO_COM_EQY` | Total debt to common equity |
| `BS_TOT_ASSET` | Total assets |
| `BETA_RAW_OVERRIDABLE` | Raw beta |
| `BS_DISCLOSED_INTANGIBLES` | Disclosed intangible assets |
| `NET_OPER_PROFIT_AFTER_TAX` | Net operating profit after tax |
| `PE_RATIO` | Price to earnings ratio |
| `SALES_REV_TURN` | Sales revenue |
| `NUM_OF_EMPLOYEES` | Number of employees |
| `FNCL_LVRG` | Financial leverage |
| `HISTORICAL_MARKET_CAP` | Historical market capitalisation |
| `market` | Index membership (`SPX`, `SXXP`, `APACD`) |
| `TOBIN_Q_RATIO_BOXCOX` | Transformed Tobin's Q used in the regressions |
| `log_debt` | Log of total debt to common equity |
| `size` | Log of total assets |
| `log_employ` | Log of number of employees |
| `log_pe` | Log of price to earnings ratio |
| `log_lvg` | Log of financial leverage |

Column names follow the Bloomberg field mnemonics used to retrieve the data. The last six columns are derived variables computed by the authors.

## Source

The underlying data were obtained from Bloomberg Professional Services (Bloomberg Finance L.P.). Bloomberg was chosen as a single consistent source so that the ESG scoring methodology and sector classification are comparable across markets and sectors.


## Citation

If you use this data, please cite the paper above.


