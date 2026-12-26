# TradingView strategies (Pine Script)

Pine Script strategies and indicators for futures, mostly Nasdaq (NQ / MNQ) and S&P 500 (ES / MES). The `.txt` files are
plain Pine Script too, ready to paste into TradingView's Pine editor (12 scripts are kept in both forms; the two copies are
identical).

| Family | Files |
|---|---|
| NQ scaling (5 m) | `nq_scaling_*`, versions up to v40 (trend only) and v39 (loss shield) |
| NQ trend, squeeze, big-move, failed opening range | `nq_trend_*`, `nq_squeeze_trend_5m_*`, `nq_bigmove_5m_*`, `nq_failed_orb_5m_*` |
| AI forecast (1 h, 4 h) and NQ AI (1 m) | `ai_forecast_*`, `nq_ai_1m_*` |
| Ribbon / V1 | `st_ribbon_*`, `v1_*`, `V34_strategy_5m` |
| ES | `es_math_matrix_*`, `es_inside_bar_1h_*`, `es_failed_orb_5m_*`, `math_matrix_auto/` |
| Mean reversion | `mean_reversion/` |
| S&P 500 engines and swing retrace | `sp500-and-swing/` (`swing_retrace.pine` was a test of whether a public indicator's rules could be guessed) |

**Not financial advice.** Backtest results depend on settings, data and costs; none of these is a recommendation to
trade.

---
MIT licence (see `LICENSE`); bundled third-party libraries keep their own licences.
