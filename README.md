![C$50 Finance](assets/banner.png)

# C$50 Finance

> A stock-trading web app — register an account, quote real tickers, "buy" and "sell" shares, and track your portfolio and transaction history.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Jinja](https://img.shields.io/badge/Jinja2-B41717?logo=jinja&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?logo=bootstrap&logoColor=white)

My implementation of **Problem Set 9 (Finance)** from Harvard's **CS50x**.

---

## Overview

C$50 Finance is a Flask web app for managing a portfolio of stocks with (pretend) money. Users register, log in, look up live stock quotes through a market data API, and buy or sell shares — with every holding and transaction persisted in SQLite. The home page shows current positions, each one's live value, remaining cash, and a grand total.

## Preview

| Portfolio (logged in) | Login |
|---|---|
| ![Portfolio view](assets/portfolio.png) | ![Login](assets/login.png) |

## Features

- 👤 **Register / log in** with hashed passwords (Werkzeug)
- 💵 **Quote** real stock prices by ticker symbol
- 🟢 **Buy** shares, with cash and share-count validation
- 🔴 **Sell** shares you own
- 📈 **Portfolio** home showing holdings, live values, cash, and total balance
- 🧾 **History** of every transaction
- 🔒 **Session-based auth** — protected routes via a `login_required` decorator

## Tech Stack

| Area | Tools |
|------|-------|
| Backend | Python, Flask, Flask-Session |
| Database | SQLite (via the CS50 SQL library) |
| Templating | Jinja2 + Bootstrap |
| Auth | Werkzeug password hashing |
| Market data | IEX-style quote API |

## Getting Started

```bash
git clone https://github.com/MatthewMacri/Finance-CS50-Project.git
cd Finance-CS50-Project/finance

python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

# A market-data API key is required for live quotes:
export API_KEY=your_api_key_here

flask run        # http://localhost:5000
```

> Registration, login, and the portfolio page work without a key; **Quote / Buy / Sell** need a valid `API_KEY` to fetch live prices.

## Project Structure

```
finance/
├── app.py            # Routes: register, login, quote, buy, sell, history
├── helpers.py        # lookup(), usd(), apology(), login_required
├── templates/        # Jinja2 pages (index, buy, sell, quote, history, …)
├── static/           # Styles
├── finance.db        # SQLite database (users, orders)
└── requirements.txt
```

## Credits

The problem specification is part of [Harvard CS50x](https://cs50.harvard.edu/x/). This repository contains **my own implementation** of the assignment.

## Author

**Matthew Macri** — [LinkedIn](https://www.linkedin.com/in/m-macri/) · [GitHub](https://github.com/MatthewMacri)
