# KO / PEP Pairs Trading Research

An end-to-end research project that tests a simple mean-reversion hypothesis: when Coca-Cola (`KO`) and PepsiCo (`PEP`) diverge unusually far from their historical relationship, can a market-neutral long/short trade profit when the spread converges?

> Research and education only — not investment advice or a live-trading system.

## The trade in plain English

KO and PEP are large consumer-beverage companies that may share some economic drivers. The strategy does **not** trade because one stock rose or fell on a given day. It trades when their *statistical relationship* is unusually stretched.

| Spread state | Position | Thesis |
| --- | --- | --- |
| KO is relatively expensive vs. PEP | Short KO, buy PEP | The spread will narrow |
| KO is relatively cheap vs. PEP | Buy KO, short PEP | The spread will rise back toward normal |

The position is sized using a hedge ratio, so it is designed to express the relative view rather than simply bet on the direction of the overall stock market.

## What the V2 notebook does

`notebooks/KO_PEP_Pairs_Trading_V2.ipynb` is the main notebook. It:

- Downloads adjusted daily KO and PEP prices with `yfinance`.
- Splits the data chronologically into training (70%) and out-of-sample test (30%) periods.
- Estimates a log-price hedge ratio and tests the historical relationship with correlation, ADF, and cointegration diagnostics.
- Builds rolling, no-look-ahead relationship diagnostics and a rolling Z-score of the residual spread.
- Enters at a configurable Z-score threshold, exits near mean reversion, and applies a stop threshold.
- Uses actual share quantities, gross exposure controls, transaction costs, an equity curve, and a per-trade ledger.
- Compares a baseline strategy with a regime-aware strategy that avoids trades when the relationship appears weak.
- Calculates return, Sharpe ratio, maximum drawdown, win rate, and compares the strategy with KO, PEP, and equal-weight buy-and-hold benchmarks.
- Checks nearby signal parameters for robustness and includes an optional training-only multi-pair screening section.

## Research safeguards

- **Out-of-sample testing:** the train/test split is chronological; the test period is not used to fit the static training relationship.
- **No look-ahead rolling inputs:** each rolling diagnostic is estimated only from observations available before that trading day.
- **Trading frictions:** each transaction leg includes a configurable cost (default: 5 bps).
- **Relationship filter:** rolling correlation, ADF p-value, and cointegration p-value can block new entries when the pair appears to have broken down.
- **Robustness over cherry-picking:** a small parameter grid examines whether results depend on one precise set of thresholds.

These controls improve the quality of a backtest; they do not guarantee that a strategy will perform in the future.

## Repository layout

```text
.
├── notebooks/
│   ├── KO_PEP_Pairs_Trading_V1.ipynb  # Original exploratory backtest
│   └── KO_PEP_Pairs_Trading_V2.ipynb  # Main, expanded research notebook
├── requirements.txt
└── README.md
```

## Run locally

Requires Python 3.10+.

```bash
git clone https://github.com/zairalaraib/pairs-kovpep.git
cd pairs-kovpep
python -m venv .venv
source .venv/bin/activate       # Windows: .venv\\Scripts\\activate
pip install -r requirements.txt
jupyter lab
```

Open `notebooks/KO_PEP_Pairs_Trading_V2.ipynb` and run all cells. The notebook downloads current historical data when it runs, so results can change over time. It also runs directly in Google Colab; install commands are included in the notebook.

## Key concepts

- **Correlation:** whether KO and PEP returns tend to move in the same direction.
- **Cointegration:** whether the price series have a stable long-run relationship, even when each price itself trends.
- **Hedge ratio:** the relative amount of PEP used to hedge a KO position in the spread.
- **Spread:** KO log price minus the fitted KO-vs-PEP relationship.
- **Z-score:** how unusual the current spread is relative to its recent history.
- **ADF test:** a test used here to assess whether the residual spread is stationary, a key mean-reversion assumption.

## Limitations and next steps

This is a daily-frequency historical simulation. It does not model borrow availability/fees, slippage beyond the simple cost assumption, taxes, corporate-action edge cases, or live execution. Sensible extensions would be walk-forward parameter selection, broader universe screening, liquidity and borrow constraints, and paper-trading validation.

## License

No license has been selected yet. Add one before allowing reuse by others.
