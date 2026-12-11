# cryptoBot

A Python bot that automates **Bitcoin arbitrage** between two exchanges: [Bitfinex](https://www.bitfinex.com) (BTC/USD) and [Bitso](https://bitso.com) (BTC/MXN). It watches both markets, buys where Bitcoin is cheaper, sells where it's more expensive, and moves funds between the exchanges to be ready for the next opportunity.

## Context

I built this in 2018 at **Catalyst**, for a manager who wanted to automate his crypto investments. It was fully functional: it placed real orders and made real withdrawals on both exchanges.

> ⚠️ This is a 2018 project. Both exchanges have changed their APIs since then, so the bot will most likely not work as is. It's here as a record of the work, not as a maintained tool.

## How it works

Every cycle (60 seconds by default), the bot:

1. **Reads both markets.** It gets the best bid and ask prices and the order book depth on each exchange, and converts Bitso's Mexican pesos to US dollars with the [CurrencyLayer](https://currencylayer.com) API, so the two prices can be compared.
2. **Looks for an opportunity.** The engine compares the bid on one exchange with the ask on the other. If the gap is bigger than the threshold (5% by default), it's an arbitrage opportunity.
3. **Checks it's safe.** It only trades if both order books are deep enough to fill the order, plus a safety buffer (30% by default), so a big order doesn't move the price against it.
4. **Trades.** It sells Bitcoin on the expensive exchange and buys it on the cheap one, in the same step.
5. **Rebalances.** After a trade, one exchange is left with too much Bitcoin and the other with too much cash. The bot waits until the two prices are close again (within 1% by default) and then withdraws Bitcoin from one exchange to the other, so each holds the target split of crypto and cash (50% by default). Before rebalancing, it **simulates the result** and only goes ahead if the total value doesn't go down. If the gap flips the other way first, it does a reverse arbitrage instead.

## Built to survive restarts

The bot handles real money, and orders and withdrawals can take minutes to complete, so a crash in the middle of a cycle can't be allowed to lose track of anything.

- The bot is a **state machine** with 8 states: read the market, look for opportunities, prepare the transaction, place the order, wait for the order, withdraw, wait for the withdrawal, and end the cycle. The engine has its own states (ready, arbitrage, wait, balance, inactive).
- **Every state change is saved to MongoDB.** When the bot starts, it reads its last saved state and picks up from there, even in the middle of a withdrawal.
- Every order, withdrawal and balance check is **logged to the database**, along with the exchanges' responses.

## Project structure

| File | What it does |
|---|---|
| [`start.py`](start.py) | Entry point: reads the options and the API keys, restores the last saved state and starts the bot |
| [`bot.py`](bot.py) | The bot's state machine: market reads, orders, withdrawals and logging |
| [`engine.py`](engine.py) | The decision logic: when to trade, when to rebalance, and how much |
| [`mainAPI.py`](mainAPI.py) | One interface for both exchanges, so the bot doesn't need to know which one it's talking to |
| [`bitfinex/`](bitfinex/), [`bitso/`](bitso/) | API clients for each exchange (the Bitso data models are adapted from the MIT-licensed `bitso-py` by Mario Romero) |
| [`db.py`](db.py) | MongoDB storage for states and logs |
| [`config.py`](config.py) | Supported exchanges, currencies and trading pairs |
| [`tests_decisiones.py`](tests_decisiones.py) | Scenarios to check the engine's decisions with made-up prices and balances |

## Running it

The bot runs on **Python 2.7**, with `requests` and `pymongo`, and needs a **MongoDB** instance running on `localhost:27017`.

1. Put your exchange API keys in `~/.keys.json`:

   ```json
   {
     "bitfinex": { "key": "…", "secret": "…" },
     "bitso":    { "key": "…", "secret": "…" }
   }
   ```

2. Set your CurrencyLayer key in `CURRENCY_LAYER_KEY`, in `bot.py`.
3. Run it:

   ```
   python start.py
   ```

You can tune the bot with these options:

| Option | Default | What it does |
|---|---|---|
| `-t` | `5.0` | Price gap (%) between the exchanges needed to trade |
| `-b` | `1.0` | Price gap (%) under which the bot rebalances funds |
| `-i` | `60` | Seconds between cycles |
| `-p` | `50` | Percentage of the balance to keep in crypto |
| `-e` | `30` | Extra depth (%) the order books need before a trade |

## Built with

Python · MongoDB · Bitfinex API · Bitso API · CurrencyLayer API
