# Vladislav Pavel

**Aspiring quant trader building things with probability, markets, and machine learning.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat)](https://www.linkedin.com/in/vladislav-pavel/)

Hey there! I'm a self-taught aspiring quant trader, and I'm drawn to problems involving probability, pricing and game theory. Here are a few things I've built along the way.

---

### [Prší against a neural network](https://github.com/VladPaul42/prsi-against-neural-network)

https://github.com/user-attachments/assets/9cacd9e5-1765-46ce-a85d-fadaabe50122

What you're watching is two neural networks playing each other at Prší, a Czech card game.

They can't search for the best move the way a chess engine does. First, of the 32 cards you only see the ones in your hand, so *Prší is a game with incomplete information.* Second, how you got to a position matters: a good player picks up hints about the other hand without ever seeing it, so *Prší is a non-Markovian game.*

To handle both, the bot uses information-set Monte Carlo tree search. It imagines one possible deal at a time, and a network trained with PPO guides the search. The network trained over seven generations, each playing against all the earlier ones. The game runs on a browser card table where you can play the bot, or sit back and watch two of them think.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

[→ View repo](https://github.com/VladPaul42/prsi-against-neural-network)

---

### [Kalshi Dutch Book Arbitrage](https://github.com/VladPaul42/kalshi-dutch-book-arbitrage)

![Watchlist and live WebSocket edges](https://github.com/VladPaul42/kalshi-dutch-book-arbitrage/raw/HEAD/ProjectMedia/watchlist-live-edges.png)

Some Kalshi events can only resolve one way: one team wins the tournament, one party takes the seat. Exactly one contract pays $1.00, so the prices of all the legs are tied to 100 cents. Every now and then the order book breaks that rule by more than the fees. When it does, trading the whole basket pays off whoever wins, as long as every leg fills. That's a Dutch book.

This project scans every open event and keeps the ones that are actually tradeable. It watches their order books live over WebSocket and sends the basket only when the after-fee edge clears the bar. Prices are exact decimals, orders are crash-safe, and dry mode is on by default.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat)
![httpx](https://img.shields.io/badge/httpx-4B8BBE?style=flat)
![RSA--PSS signing](https://img.shields.io/badge/RSA--PSS_signing-555555?style=flat)

[→ View repo](https://github.com/VladPaul42/kalshi-dutch-book-arbitrage)

---

### [Fair Tontine Toolbox](https://github.com/VladPaul42/fair-tontine-toolbox)

![Annuity volatility surface](https://github.com/VladPaul42/fair-tontine-toolbox/raw/HEAD/docs/plots/annuity-volatility-surface.png)

A tontine is a retirement pool where survivors inherit the shares of members who die. No insurer has to hedge against people living too long, which makes it cheaper than an annuity. The catch: put a 50-year-old and a 70-year-old in the same pool on equal terms, and the younger one quietly lives off the older.

Milevsky & Salisbury (2016) found a fix: give each member a participation rate π that scales their claim. These notebooks solve for π, exactly for a few cohorts and with a delta-method approximation for pools of thousands, then stress-test the result with Monte Carlo. The result: a 70-year-old needs about twice the claim per dollar of a 40-year-old to get an equally fair deal.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)

[→ View repo](https://github.com/VladPaul42/fair-tontine-toolbox)

---

### [Quant Dashboard](https://github.com/VladPaul42/quant-dashboard)

![Daily return distribution with normal fits and 5% VaR lines](https://github.com/VladPaul42/quant-dashboard/raw/HEAD/ProjectMedia/QDscreenshot5.png)

Upload a CSV of daily returns and get the full picture of a portfolio against its benchmark. You see growth of $1, drawdowns, rolling Sharpe and Sortino, and VaR and CVaR. You also get CAPM and Fama–French three- and five-factor regressions with t-statistics. Pictured: how fat the tails really are compared to a normal curve.

Everything runs locally, with no API keys, no market feed, and no database. Every formula is written out in the README, so you can trace each number on the page back to its math.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat)

[→ View repo](https://github.com/VladPaul42/quant-dashboard)

---

### Bootsman Analytics

![Bootsman Analytics, catch against fuel for two ships](bootsman.png)

A desktop app requested and deployed by a fishing company. Each month, for each ship, it records tons of fish caught and tons of fuel burned. You can compare ships over time, see what share of the fleet each one landed, and fit a line through catch against fuel: how much extra fuel a ship burns per extra ton of fish, and how tightly the two move together.

The numbers stay on their computers, and so does the code, which is why this one has no repository.

![Tauri](https://img.shields.io/badge/Tauri-FFC131?style=flat&logo=tauri&logoColor=black)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat&logo=plotly&logoColor=white)
