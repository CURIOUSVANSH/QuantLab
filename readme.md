# 📈 Quant Lab

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

Quant Lab is a small quant finance dashboard that runs in your browser. It does three things in one pass: it looks for a good mix of assets, tests a simple trading strategy on past prices, and simulates how an investment could play out over time. The whole thing is one HTML file, so there is nothing to install and nothing to run on a server.

It was built by CURIOUSVANSH as a learning project.

## 🚀 Getting started

Download `QuantLab.html` and open it in any modern browser. Results appear straight away, and they update as you change the inputs.

The charts use Chart.js, which loads from a CDN. If the CDN can't be reached, the numbers still calculate and you'll see a warning where the charts would be.

## 🧠 What it does

🔍 The **portfolio optimiser** tries a few thousand random mixes of four assets. For each mix it works out the expected return, the risk (volatility) and the Sharpe ratio, which measures return against risk. The best mix is marked on a chart of all the portfolios.

📊 The **backtester** runs a moving-average strategy on one asset. It holds the asset when the short average is above the long average, and holds cash otherwise. It compares the result with simply buying and holding, and reports the return, drawdown, win rate and number of trades. Each day's decision only uses information from the day before, so the test doesn't cheat by looking ahead.

🎲 The **Monte Carlo simulator** takes the best mix and runs thousands of random futures based on its past behaviour. It tells you the chance of losing money, the median outcome, and a reasonable bad and good case.

🌗 There's a light and dark theme. Use the sun/moon switch in the top right.

## 🎛️ Inputs

| Input | Allowed values |
|---|---|
| Random seed | Whole number, 0 to 2,147,483,647 |
| Portfolios to test | 100 to 20,000 |
| Short MA (days) | 2 to 250, must be less than the long MA |
| Long MA (days) | 3 to 500 |
| Starting cash | 1 to 1,000,000,000 |
| Simulations | 100 to 20,000 |
| Years ahead | 1 to 5 |

If you enter something outside these ranges, the page tells you what to fix and keeps showing the last valid results. The same seed always gives the same results.

## 🔢 How the numbers work

Returns are annualised using 252 trading days. The risk-free rate is fixed at 2%. The random numbers come from a seeded generator, so you can reproduce any run. The Monte Carlo model assumes daily returns are random with a constant average and volatility.

## 🧪 The data

The prices are generated, not real. The four assets are named StockA to StockD and are placeholders. I did this so the page works offline and every run can be reproduced. To use real prices, replace the `makePrices()` function in the file with code that returns one price series per asset.

## 🐍 Python versions

The `project1`, `project2` and `project3` scripts do the same three jobs in Python, one script each, and each one saves a chart. They need numpy, pandas and matplotlib:

```
pip install numpy pandas matplotlib
py project1_portfolio_optimiser.py
py project2_backtester.py
py project3_monte_carlo_simulator.py
```

## ✅ Testing

I tested the calculations with a set of checks, including edge cases such as flat prices, zero volatility and invalid input. I also tested the page itself in a simulated browser, covering error messages, the theme switch and running with and without Chart.js. The visual look and the animation were not checked on real devices, so if something looks off on your screen, please say so.

## ⚠️ Limits to keep in mind

This is a teaching tool. The prices are synthetic, so the results describe the model, not any real market. The backtest only covers one asset, with no trading fees or slippage. The optimiser uses random search, which is simple but not how professional tools work. The Monte Carlo model assumes returns are normally distributed, and real markets don't always behave that way. Past performance doesn't predict future results.

🚫 This is not financial advice.

## 👤 Credit

Made with ❤️ by CURIOUSVANSH.