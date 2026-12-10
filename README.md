# Stock Networks and Portfolio Diversification

This project explores how stock-return correlations form networks, how those networks relate to economic sectors and market volatility, and whether network information can help construct a diversified portfolio.

The complete analysis is in [`SI608_Stock_Network_Final.ipynb`](SI608_Stock_Network_Final.ipynb). The notebook includes data preparation, network construction, portfolio backtests, results, and visualizations.

## Research questions

1. **Network structure and market volativity:** How closely do stock-correlation communities match GICS sectors, and how does this relationship vary with market volatility?
2. **Portfolio construction:** Can network information help build a portfolio with competitive risk-adjusted performance compared with simpler stock-selection rules and equity ETFs?

## Data

| Data | Source and use |
| --- | --- |
| Stock prices | [`DataSet.xlsx`](DataSet.xlsx), `StockPrice` sheet, from [The multiplex stock market network](https://doi.org/10.17632/kc5chp4tzd.1). Daily prices are converted to simple daily returns. We construct our own networks. |
| Market volatility | [`VIXCLS.csv`](VIXCLS.csv), a local snapshot of the [CBOE Volatility Index from FRED](https://fred.stlouisfed.org/series/VIXCLS), aligned to stock dates. |
| Sector labels | [`sp500.html`](sp500.html), a snapshot of the [public S&P 500 company list](https://en.wikipedia.org/wiki/List_of_S%26P_500_companies). Tickers are matched to GICS sector labels. |
| ETF prices | Local Yahoo Finance adjusted-close snapshots in [`external_data/`](external_data/): SPY, VOO, IVV, VTI, QQQ, and BIL. Equity ETFs are benchmarks; BIL is used as a Treasury-bill proxy. |

The original price dataset contains **465 stocks and 2,500 trading days**, from April 8, 2013 to March 10, 2023. We match **404 stocks** to sector labels across **11 sectors** and list the 61 unmatched tickers in the notebook. All 2,500 price dates have a matching VIX observation in the included snapshot.

The sector labels are a current snapshot rather than point-in-time classifications. The original retrieval times of the VIX and sector snapshots were not recorded; the notebook records file hashes for traceability.

## Methods

### Networks and market stress

- Use 60-trading-day windows, advancing 20 trading days at a time. The structural analysis contains 123 windows for each network specification.
- Build a **global top-10% network** from the strongest absolute pairwise return correlations. Edges can represent positive or negative correlations, and their weights are correlation magnitudes.
- Build a **positive-correlation k-NN network**. For k=50, each stock selects up to 50 eligible positive neighbors; an undirected edge is retained if either endpoint selects the other.
- Use weighted Louvain community detection, sector assortativity, same-sector edge share, normalized mutual information (NMI), and adjusted Rand index (ARI). A label-shuffle test provides a random-label comparison for the same-sector edge share.
- Relate window-level network measures to average VIX using Newey–West standard errors. These regressions describe same-window associations, not causation.
- Repeat the structural analysis using market-adjusted residual returns. The market factor is the equal-weighted return of the other stocks in the window: each stock is left out of its own factor.

### Portfolio and benchmarks

The main candidate uses the **k=50 network**. At each rebalance, it cycles through Louvain communities and selects stocks with low weighted degree. The portfolio begins with **30 equal-weighted stocks**, with no more than **four per GICS sector**.

We compare it with a k=50 degree-only portfolio, other network variants, a GICS-balanced low-volatility portfolio, same-universe allocation methods (equal weight, inverse volatility, HRP, minimum variance, and an MST-periphery rule), and equity ETFs. The global top-10% **portfolio** network uses positive correlations, unlike the absolute-correlation global structural network.

Signals use the previous 60 trading days. Execution is assumed at the next close, followed by a 20-trading-day holding period. Stock-portfolio returns include a modeled **25-basis-point cost on one-way turnover**; ETFs are bought once with a modeled entry cost. We report return, volatility, Sharpe ratio relative to BIL, maximum drawdown, and paired block bootstrap intervals for mean 20-day net return differences.

The notebook also tests different values of k, a walk-forward rule that selects k using past performance, volatility forecasting, and defensive overlays using BIL.

## Selected results

Results below refer to the included historical snapshots and are exploratory:

- The raw k=50 and global top-10% networks both show more same-sector edges than the shuffled-label expectation, but their communities do not perfectly match GICS sectors.
- In the full portfolio backtest, the k=50 community portfolio earned **19.76% annualized net return**, compared with **18.29%** for k=50 degree-only and **12.16%** for SPY. The bootstrap interval for the 20-day return difference versus degree-only includes zero.
- In the walk-forward evaluation period, selecting k using past performance earned **16.80% annualized**, compared with **18.24%** for fixed k=50 over that same period. The walk-forward return difference versus equal weight, degree-only, and HRP is inconclusive in the reported bootstrap comparisons.
- Adding network measures did not improve volatility-forecast RMSE in the reported test: **0.0962** versus **0.0931** for past volatility plus VIX.

These results do not establish that the network strategy will outperform in future periods. Full tables, uncertainty intervals, and qualifications are in the notebook and [`result/`](result/).

## Project files

```text
stock_network-main/
├── SI608_Stock_Network_Final.ipynb  # Complete analysis
├── DataSet.xlsx                     # Stock prices
├── VIXCLS.csv                       # FRED VIX snapshot
├── sp500.html                       # Public company and sector snapshot
├── external_data/                   # ETF adjusted-close snapshots
├── requirements.txt                 # Python dependencies
└── result/                          # Exported figures, CSV tables, and tables.md
```

## Run the notebook

Use Python 3.12 and open the project folder as the working directory. The notebook's first code cell contains commented one-time setup commands; leave them commented during normal analysis runs.

For a new environment on macOS or Linux, run the following in a terminal from the project folder:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows, activate the environment with `.venv\Scripts\activate` instead. In VS Code, open the project folder, open the notebook, and select the `.venv` Python environment as the kernel. `ipykernel` is included in the requirements.

Run the cells in order. The included snapshots allow the analysis to use local data; if a snapshot is missing, the notebook may attempt to retrieve its public source. Installing packages requires internet access. A full run can take several minutes because it rebuilds rolling networks and portfolio benchmarks. Section 9 writes figures and tables to `result/` and may overwrite earlier exports there.

## Limitations

- The fixed stock universe may introduce survivorship and look-ahead bias, and current sector labels may not match historical classifications.
- The treatment of dividends in the supplied stock prices should be confirmed before interpreting stock-versus-adjusted-ETF return comparisons as directly equivalent.
- k=50 and other choices were considered after inspecting the historical sample. Walk-forward selection uses past returns to choose k, but the research design and universe are not a locked independent holdout.
- Transaction costs are stylized and do not fully capture spreads, market impact, taxes, or liquidation costs.
- Network associations with VIX are contemporaneous, and bootstrap intervals do not establish causation or guarantee future performance.
