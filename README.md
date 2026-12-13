# Unraveling Bitcoin: a Power BI analysis of global trends and economic impact

> An interactive Power BI report with 14 dashboards that relates Bitcoin to economic, regulatory, social and market indicators across 2013–2023, built on a star-schema data model with DAX measures.

![Bitcoin price over time dashboard](images/05-price-over-time.png)

**Role:** data modelling, DAX, dashboard design, analysis · **Team:** Constança Matos, Diana Gomes, Inês Maneta, Maria Marques
**Context:** university project. The group acted as a fictional BI consultancy (*HerSight Consulting*) in a **simulated** engagement for the International Monetary Fund. The IMF is the imagined client, not a data source and not affiliated with this work.
**Tools:** Power BI · DAX · Power Query · Python (tweet sentiment) · star-schema modelling

## Business question
*Does Bitcoin behave like a hedge, a speculative asset, or an indicator of economic stress, and what drives its adoption?*

## What's inside
Fourteen dashboards covering: community profile · price trends · GDP growth · inflation · adoption & regulation · unemployment · currency depreciation · CO₂ emissions · gold & S&P 500 · exchange market share · sentiment · price prediction · institutional investment · resilience in financial crises.

| | |
|---|---|
| ![Community](images/04-community-overview.png) | ![Regulation](images/08-adoption-regulation.png) |
| ![Gold & S&P 500](images/12-gold-sp500.png) | ![Sentiment](images/14-sentiment-analysis.png) |

## Data model
- Star schema with a shared **date dimension** and a **geographic dimension**; no many-to-many relationships
- 60+ DAX measures (growth rates, YoY changes, correlations, shares, rankings)
- Sources: CoinGecko, Coin.Dance, Bitcoinity, World Bank, Statista, Kaggle datasets, Atlantic Council, BitcoinTreasuries, Google Trends and tweets (sentiment scored with a Python library)

## Selected findings
- Average BTC price in the period **≈ $19.0K**, peak **≈ $106.2K**
- Weak correlation between Bitcoin activity and GDP growth, inflation and unemployment. Adoption looks shaped by factors other than macro indicators alone
- Of 60 countries tracked, **28.3% have full regulation**, **16.7% a general ban**, **54.1% treat Bitcoin as legal**
- **122** institutional participants hold about **12K BTC (≈ 0.06% of supply)**
- Tweet sentiment is neutral to slightly positive (average score **0.11**; 38.7% positive, 8.3% negative)

## Honest notes
- **Price prediction dashboard** visualises a *pre-existing Kaggle forecast dataset* (R² 1.00, RMSE 786.28, MAE 325.99). It is **not** a model built by the team, and an R² of 1.00 is a flag that the forecast may have been evaluated in-sample. Treat it as a demonstration of dashboarding, not forecasting skill.
- Correlations are descriptive and do not imply causation.
- Data is from public sources and was not re-published here.

## Repository
```
bitcoin-business-intelligence/
├── Presentation.pdf                             # dashboard walkthrough
├── report/Bitcoin-BI-Report.pdf                 # written report
├── images/                                      # dashboard screenshots
└── README.md
```
> The Power BI file (`Unraveling Bitcoin.pbix`, about 31 MB) is not stored here. If you add it, use [Git LFS](https://git-lfs.com) or a GitHub Release.
