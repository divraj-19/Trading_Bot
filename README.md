

## Features

-Place Market and Limit orders on Binance Futures Testnet (USDT-M)
-Support both sides: BUY and SELL
-Accept and validate user input via CLI (e.g., argparse / Typer / Click):
symbol (e.g., BTCUSDT)
side (BUY/SELL)
order type (MARKET/LIMIT)
quantity
price (required for LIMIT)
-Print clear output:
order request summary
order response details (orderId, status, executedQty, avgPrice if available)
success/failure message


---


---

## Project Structure

```
.
├── bot/                          # Core backend logic (interface-agnostic)
│   ├── client.py                 # Binance API client wrapper
│   ├── orders.py                 # Order execution logic
│   ├── validators.py             # Input validation
│   ├── logging_config.py         # Centralized logging configuration
│   └── __init__.py
│
├── client/
│   ├── cli.py                    # CLI entry point
│   └── streamlit_app.py          # Streamlit UI
│
├── logs/
│   └── trading_bot.log
│
├── README.md
├── requirements.txt
└── .gitignore
```

---


