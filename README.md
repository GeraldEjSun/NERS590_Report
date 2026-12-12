# PDV-q on S&P 500 data — NERS 590 final report

LaTeX source and figures of the final report: path-dependent volatility with a fluctuating inverse temperature (PDV-q), tested on S&P 500 returns, VIX, 5-minute SPY and SPX options.

| File | Content |
|---|---|
| `PDVq_Final_Report.pdf` | compiled final report (from `main.tex`) |
| `main.tex` | final report (10 pages): 1 Introduction (why Black-Scholes fails; the PDV-q terms), 2 Data and test design, 3 Experiments (3.1 VIX vs GARCH, 3.2 origin of the fat tails, 3.3 Monte Carlo option pricing, 3.4 hedging), 4 Conclusion |
| `main_long.tex` | long version (19 pages); chapters from `Chapter_long/` |
| `Chapter/` | `abstract`, `sec1_introduction`, `sec2_data`, `sec3_experiments`, `sec3_1_vix`, `sec3_2_tails`, `sec3_3_pricing`, `sec3_4_hedging`, `sec4_conclusion`, `bibliography` |
| `Chapter_long/` | sections of the older long version |
| `Figures/` | `sfig1-4`: the four figures of `main.tex`; `fig01-23`: figures of the long version |

Overleaf: compiler pdfLaTeX; `main.tex` is the main document. To build the long version, choose `main_long.tex` under Menu → Main document. The bibliography is inline, no BibTeX needed.
