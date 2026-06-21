A research notebook that builds two **smart-beta portfolio construction methods** on
end-of-day equity data and measures how well each tracks a market-cap-weighted index.
Part 1 weights stocks by dividend yield (_an alternative-weighting smart-beta ETF_); Part 2
solves a convex optimization that minimizes portfolio variance while staying close to the
index (_a minimum-volatility ETF_). The dataset is end-of-day data from Quotemedia.  

> Conclusion:  
I learned the two main ways to build a smart-beta fund, re-weighting an
> index by a fundamental signal versus optimizing weights directly, and how to express
> index-tracking as a convex objective that trades portfolio variance against distance
> from the benchmark. Furthermore, I judged a portfolio not just by returns but by its
> tracking error and rebalancing turnover.  

## What it does

**Part 1: Smart Beta Portfolio (dividend-weighted)**  
1. **Simulated index**:  
Build a market-cap-style benchmark by weighting stocks on daily dollar volume (`generate_dollar_volume_weights`).  
1. **Dividend weighting**:  
Weight the ETF by each stock's total dividend yield over time (`calculate_dividend_weights`).  
1. **Returns**:  
Compute per-stock returns and roll them up into index/ETF returns (`generate_returns`, `generate_weighted_returns`).  
1. **Performance vs. index**:  
Cumulative returns and the annualized **tracking error** between ETF and benchmark (`calculate_cumulative_returns`, `tracking_error`).  

**Part 2: Portfolio Optimization (minimum-volatility)**  
1. **Covariance**:  
Estimate the covariance matrix of returns for the portfolio variance (`get_covariance_returns`).  
1. **Convex optimization**:  
With cvxpy, minimize `xᵀPx + λ‖x − index‖₂` subject to long-only, fully-invested weights, balancing low variance against tracking the index (`get_optimal_weights`).  
1. **Rebalancing**:  
Re-optimize on a rolling look-back window every *n* days (`rebalance_portfolio`).  
1. **Turnover cost**:  
Measure the annualized portfolio turnover from rebalancing (`get_portfolio_turnover`).  

The headline numbers the notebook produces, on the large dollar-volume universe:

| Portfolio | How it's built | Annualized tracking error vs. index |
| --- | --- | --- |
| Part 1:  dividend-weighted ETF | re-weight the index by total dividend yield | **0.102** |
| Part 2:  optimized min-variance ETF | convex optimization, single set of weights (λ = 2.0) | **0.058** |

**Optimization tracks the index almost twice as tightly.** Choosing weights by minimizing
`xᵀPx + λ‖x − index‖₂` roughly halves the tracking error of the simple dividend-weighting
scheme (0.058 vs. 0.102), the optimizer trades a little distance from the index for a
large drop in variance.

**That tighter tracking isn't free.** Rebalancing the optimized portfolio every 5 days on
a 250-day rolling look-back window gives an **annualized turnover of ≈16.7×**, i.e. the
portfolio is effectively traded over sixteen times a year, so transaction costs would eat
into the benefit. The notebook makes the variance-vs-tracking-vs-turnover trade-off
explicit rather than just reporting a return.

Supporting charts (interactive **Plotly** figures under [`graphs/`](graphs), open the
HTML in a browser to zoom, pan, and hover (though I find them somewhat difficult to read at times):

- **Index vs. ETF weights**:  
Ticker-by-date heatmaps showing where the two weighting schemes diverge ([`IndexWeights.html`](graphs/IndexWeights.html), [`ETFWeights.html`](graphs/ETFWeights.html)).
- **Returns**:  
Per-stock and weighted index/ETF return heatmaps ([`CloseReturns.html`](graphs/CloseReturns.html), [`IndexReturns.html`](graphs/IndexReturns.html), [`ETFReturns.html`](graphs/ETFReturns.html)).
- **Covariance structure**:  
The return correlation matrix with dendrograms, surfacing clusters of stocks that move together, the structure the optimizer exploits ([`CovarianceReturnsCorrelationMatrix.html`](graphs/CovarianceReturnsCorrelationMatrix.html)).

## Run it

Open the notebook for the full walkthrough, code, and interactive Plotly charts:

```bash
pip install -r requirements.txt
jupyter notebook smart_beta_and_portfolio_optimization.ipynb
```

> **Used:** python · pandas · numpy · cvxpy · scipy · plotly

See [`smart_beta_and_portfolio_optimization.ipynb`](smart_beta_and_portfolio_optimization.ipynb) for the complete analysis.
