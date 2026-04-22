## Table of Contents
 
- [About](#about)
- [Getting Started](#getting-started)
- [Dashboard](#dashboard)
  - [Active Orders](#active-orders)
  - [Price Chart](#price-chart)
  - [Trading Details](#trading-details)
  - [Order History](#order-history)
  - [Trading Panel](#trading-panel)
  - [Top Panel](#top-panel)
- [Tips for Using the Simulator](#tips-for-using-the-simulator)
- [Using Python Agent](#using-python-agent)
  - [handle_market_data Method](#handle_market_data-method)
  - [trade Method](#trade-method)
  - [Agent Deploy](#agent-deploy)
  - [Other Ways to Trade with Agent](#other-ways-to-trade-with-agent)
---
 
## About
 
Welcome to Honicoin Crypto, a trading simulator designed to mimic a realistic experience of market mechanics.
 
This document will guide you through the different components of the interface and how to place, manage and understand trades.
 
This trading simulator extension is built upon work of **Ing. Vladimíra Kimlová** and this project would not be possible without her contribution.
 
---
 
## Getting Started
 
Before we dive into the vast world of stock trading, best price hunting and graph gazing, on this platform (or almost any other), you cannot do this without an account.
 
To create an account, go to https://honicoin.site/register where you may insert your email and password with verification and continue with the registration process.
 
![Figure 1: Register page preview](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/register_page_preview.png)
 
You will then be redirected to the login page, where you may continue to sign in.
 
---
 
## Dashboard
 
Every important action is done in the dashboard below.
 
![Figure 2: Dashboard preview](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/Dashbord_preview.png)
 
> Overview of Honicoin Crypto Dashboard showing various panels containing trading information.
 
---
 
### Active Orders
 
This panel, located on the left of the screen, displays all current 🟩 **Buy** and 🟥 **Sell** orders.
 
It provides an overview of the market's ongoing activity, showing the prices and quantities at which buyers and sellers are willing to transact.
 
| Term | Description |
|------|-------------|
| **Price** | The price per stock unit being offered by buyers and sellers |
| **Quantity** | The number of shares available at the specified price |
| **Buy orders (green)** | Prices at which buyers are willing to purchase stocks |
| **Sell orders (red)** | Prices at which sellers are willing to sell their stocks |
| **Bid price** | The highest price that buyers are willing to pay for a stock |
| **Ask price** | The lowest price that sellers are willing to accept for a stock |
 
![Figure 3: Active Orders](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/active_orders_preview.png)
 
---
 
### Price Chart
 
The price chart panel, located in the middle of the screen, shows the movement of stock prices over time.
 
| Line | Description |
|------|-------------|
| 🟢 **Green line** | Best Bid Price — the highest price buyers are offering |
| 🔴 **Red line** | Best Ask Price — the lowest price sellers are willing to accept |
| 🟡 **Yellow dotted line** | Mid Price — arithmetic mean of best Bid and Ask |
 
Use the **Product switch** to change to a different product to trade.
 
Use this chart to track market trends and time your entries and exits. The closer the bid and ask prices are to each other, the higher the liquidity in the market.
 
![Figure 4: Price Chart](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/price_chart_preview.png)
 
> Price Chart showing last hour of price changes.
 
---
 
### Trading Details
 
Located in the bottom left corner, the Trading Details panel shows:
 
- **Mid Price** — arithmetic mean of Best Bid and Best Ask
- **Imbalance** — represents the imbalance of Buy and Sell orders on the market, $Imb \in [-1, 1]$
A negative imbalance means sell orders outweigh buy orders, a positive imbalance means the opposite.
 
---
 
### Order History
 
In the bottom middle you can find logs with details of your previous orders:
 
| Column | Description |
|--------|-------------|
| **Side** | Buy or Sell |
| **Price** | Executed price |
| **Qty** | Quantity of shares |
| **Status** | Order status |
| **Time** | Time of the order |
 
![Figure 5: Order History](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/order_history_preview.png)
 
> Order History filled with cancelled orders.
 
---
 
### Trading Panel
 
This section contains the tools needed to interact with the market:
 
- **Product selection** — choose which stock to trade
- **Side toggle** — switch between Buy and Sell
- **Price** — set your desired price
- **Quantity** — set number of shares

![Figure 6: Trading Panel](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/trading_panel_preview.png)
 
---
 
### Top Panel
 
The top panel displays:
 
- **Balance** — your current funds available for buying stocks
- **Portfolio** — your current stocks' value based on Mid Price
- **User dropdown** — contains email, theme switch, language switch and logout button

![Figure 7: Top Panel](https://raw.githubusercontent.com/MrEll3n/limit-order-market-simulator/refs/heads/main/docs/user_manual/img/top_panel_preview.png)
 
---
 
## Tips for Using the Simulator
 
- **Set Realistic Price Targets** — Establish clear price targets based on technical analysis or market sentiment. Set buy orders slightly below the current price in anticipation of a dip, or place sell orders above the current price if you expect a rally. Avoid chasing prices too aggressively, as this can lead to unfavourable entry points.
- **Start Small and Learn Gradually** — Begin with small trades and gradually increase your exposure as you gain experience. The simulator is a great way to practice, but real success comes with understanding the mechanics of trading over time. Patience is key.
- **Stay Calm and Patient** — The market can be volatile and price movements can happen quickly. Stay calm and avoid making impulsive decisions based on short-term fluctuations. Sometimes it's best to wait for confirmation before acting.
---
 
## Using Python Agent
 
> **⚠️ Warning:** You may use the agent only with a registered account.
 
For automatic trading you may use an "agent" — a piece of software designated for such task.
 
The recommended way is to use the premade [`simple_login_trader.py`](https://github.com/MrEll3n/limit-order-market-simulator/blob/main/src/client/agents/simple_login_trader.py). Please ensure that you have installed all dependencies. See the [README — Installation Guide](https://github.com/MrEll3n/limit-order-market-simulator#getting-started).
 
```python
if __name__ == "__main__":
    HOST = "https://honicoin.site"
 
    config = requests.get(f"{HOST}/api/config").json()
    config["HOST"] = HOST
 
    trader = SimpleLoginTrader(name="BOTname", server="server", config=config)
 
    # Option A: authenticate with email + password (generates a new API key)
    trader.login_via_credentials("bot@example.com", "password")
 
    # Option B: authenticate with a saved API key (reuses existing key)
    # trader.login_via_apikey("sk-your-api-key")
 
    trader.start_subscribe()
```
 
| Argument | Description |
|----------|-------------|
| `HOST` | The site where the agent authenticates |
| `name` | Sender name used in [FIX protocol](https://en.wikipedia.org/wiki/Financial_Information_eXchange) |
| `server` | Destination in FIX protocol |
 
You can authenticate in two ways:
 
- **Option A** — `login_via_credentials()` — use your email and password
- **Option B** — `login_via_apikey()` — use an API key generated via `/api/account/apikey`
> **ℹ️ Note:** For sending HTTP requests, you may use [Bruno app](https://www.usebruno.com/) or the `curl` tool in terminal.
 
To generate an API key:
 
```bash
curl -X POST https://honicoin.site/api/account/apikey \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "api-key-name"}'
```
 
---
 
### handle_market_data Method
 
This method is designated for processing and analyzing market data before trading.
 
---
 
### trade Method
 
Trading logic where you specify parameters for the agent to decide when to buy or sell stocks, which stock and how many units.
 
---
 
### Agent Deploy
 
> Applies to premade `simple_login_trader.py`
 
To deploy your agent, simply run:
 
```bash
python <your_agent_name>.py
```
 
The agent will connect to Honicoin and begin trading automatically.
 
---
 
### Other Ways to Trade with Agent
 
> **⚠️ Warning:** This is purely experimental and has not been properly tested.
 
You may use REST API endpoints defined in [`rest_api.py`](https://github.com/MrEll3n/limit-order-market-simulator/blob/main/src/server/rest_api.py) to operate your account. This approach is language-agnostic — you are not bound solely to Python and FIX protocol.
 
