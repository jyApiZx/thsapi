[简体中文](README.md) · **English**

# thsapi · Stock trading and market data APIs for China A-shares

**Add A-share trading to your app with one DLL.** You don’t need to activate QMT or launch the Tonghuashun desktop client.

The Tonghuashun trading library (`thsapi.dll`) is under 20 MB. On Windows, use Python, C++, C# or Java to connect directly to your broker, check positions, place orders and cancel them.

[![Windows](https://img.shields.io/badge/Windows-10%2F11%2FServer-0078D4)](https://thsapi.com/)
[![Language](https://img.shields.io/badge/Language-Python%20%7C%20C%2B%2B%20%7C%20C%23%20%7C%20Java-3776AB)](https://thsapi.com/python.html)
[![Latency](https://img.shields.io/badge/Order%20round%20trip-45ms-2EA44F)](#latency)
[![MCP](https://img.shields.io/badge/MCP-Open%20source-6E40C9)](#open-source-mcp-servers)
[![Skill](https://img.shields.io/badge/AI-Skill-0B7A75)](#ai-skill)
[![License](https://img.shields.io/badge/Examples-Unlicense-lightgrey)](LICENSE)

- **Try paper trading without writing code.** [Download and extract the package](#installation), open `xdDemo.exe` and sign in under `模拟炒股`. Place a simulated order, cancel it or check for fills. When your strategy is ready, [test how it handles orders](#paper-trading-quick-start).
- **Millisecond order submission.** In one live test, `SendOrder` took [45 ms round trip](#latency). This measures the time until the API returns. Actual fills depend on market matching.
- **Get A-share market data on its own.** The Tongdaxin API (`HqApi.dll`) provides [batch quotes](#fetch-quotes-for-multiple-stocks), five levels of bids and asks, intraday prices and historical bars. With Tongdaxin Level 2 access, you can also retrieve [individual trades and orders](HQ_API.md#l2-逐笔成交与逐笔委托).

[Downloads and installation](#installation) · [Paper trading quick start](#paper-trading-quick-start) · [Features](#features) · [Batch quotes](#fetch-quotes-for-multiple-stocks) · [Backtest](#backtest-a-moving-average-crossover) · [AI Skill](#ai-skill) · [MCP](#open-source-mcp-servers) · [Website](https://thsapi.com/)

| Goal | API and Python package | Quick starts |
| --- | --- | --- |
| Check cash, positions, orders and fills, place and cancel orders | Tonghuashun `thsapi.dll` · `thsapi` | [Python](交易/v2/python/01_quick_query.py) · [C++](交易/v2/cpp/01_quick_query.cpp) · [C#](交易/v2/csharp/01_quick_query.cs) · [Java](交易/v2/java/QuickQuery.java) |
| Fetch batch quotes, five levels of bids and asks, intraday prices and bars | Tongdaxin `HqApi.dll` · `tdxhq` | [Python](行情/v2/python/01_l1_quick_start.py) · [C++](行情/v2/cpp/01_l1_quick_start.cpp) · [C#](行情/v2/csharp/01_l1_quick_start.cs) · [Java](行情/v2/java/L1QuickStart.java) |

## Paper trading quick start

You can try the order workflow in the demo before writing a strategy. Once you have one, use a paper account to check for missed signals and duplicate orders.

1. [Download and extract the trading package](#installation), then open `xdDemo.exe`. The demo runs without Python.
2. Select `模拟炒股` (paper trading) as your broker. Sign in with your phone number, Tonghuashun account or shareholder account. Leave the fund account field blank. See the [registration and setup guide in Chinese](模拟账户.md#同花顺模拟账户).

### Check available cash in Python

**Keep passwords out of your code.** Save your paper account settings in the demo, install the [`thsapi` Python package](#python-packages) and match the DLL to your Python architecture. Update the DLL path below.

By default, `login_from_prefs()` uses the last saved account. Confirm that it’s your paper account before running the example.

**This example only reads cash and positions. It never submits an order.**

```python
from thsapi import Client, Field, QueryCategory

with Client(r"D:\ths\thsapi.dll") as api:
    api.login_from_prefs().raise_for_status()
    fund = api.query(QueryCategory.FUND).raise_for_status()
    positions = api.query(QueryCategory.POSITIONS).raise_for_status()

    cash = fund.rows[0].get(Field.AVAILABLE_CASH) if fund.rows else None
    print("Available cash", cash if cash is not None else "Unavailable")
    print("Position rows", len(positions.rows))
```

Compare the results with the demo. Zero positions is normal for an empty portfolio. The file `login_prefs.json` contains credentials. Keep it private and out of version control.

### How do I know whether an order filled?

Confirm you are using the paper account. Test with a signal from your strategy or a single order placed manually in the simulator. Inside the `with` block above, call `api.query(QueryCategory.ORDERS)` to fetch today's orders. Change the query category to inspect fills or orders eligible for cancellation.

| Question | What to check |
| --- | --- |
| Did one signal trigger just one order? | Query today’s orders with `QueryCategory.ORDERS`. Match the time, symbol, side and quantity, then check the order IDs. |
| How many shares filled after the order call returned? | Query `QueryCategory.TRADES` for individual executions and confirm the change in positions. |
| Can I cancel the remainder of a partial fill? | Check `QueryCategory.CANCELABLE`. If the order is still eligible, cancel by order ID and check the final status and filled quantity. |

Use paper trading to test order handling. Execution prices and timing can differ in live markets. Check your broker’s account permissions and programmatic trading requirements before going live. You can also [backtest a moving average crossover offline](#backtest-a-moving-average-crossover).

## Features

- **Trading** · The Tonghuashun API supports cash and margin accounts and multiple simultaneous sessions. Query balances, positions, orders and fills, place orders and cancel them. Use execution reports where supported or poll for updates.
- **Market data** · Use Level 1 (L1) to [fetch batch quotes](#fetch-quotes-for-multiple-stocks), five levels of bids and asks, trade summaries, intraday prices and historical bars. Extended coverage includes US stocks, Hong Kong stocks and futures.
- **A-share Level 2 data** · Connect to a Level 2 server with a Tongdaxin account enabled for L2 to retrieve ten levels of bids and asks, order queues, tick-by-tick trades and individual orders. See the [Python and DLL reference in Chinese](HQ_API.md#l2-逐笔成交与逐笔委托).
- **Additional services** · IPO subscriptions, exchange-traded funds and transfers between linked bank and brokerage accounts depend on your broker and account permissions. See the [trading manual in Chinese](https://thsapi.com/trade.html).
- **Python** · The `thsapi` and `tdxhq` wrappers load saved connection settings and release buffers returned by the trading and market data libraries.
- **AI tools** · Use the [AI Skill](#ai-skill) for coding assistance or the [open-source MCP servers](#open-source-mcp-servers) to query positions and prices. MCP order submission is disabled by default.

**Can I get quotes through the Tonghuashun trading API?** Yes. `GetQuotes` accepts multiple symbols but queries them one at a time. For batch quotes, intraday prices and historical bars, see the [Tongdaxin guide in Chinese](HQ_API.md).

**Which library handles orders if I use Tongdaxin market data?** The [trading examples](交易/) place and cancel orders with Tonghuashun’s `thsapi.dll`. The repository description uses tdxapi for the [Tongdaxin market data API](行情/), which calls `HqApi.dll`. You can keep your existing data feed and use the trading library on its own.

## Installation

Download the packages from GitHub Releases. Choose 64-bit builds where possible and match each DLL to the bitness of the process loading it. The [Unlicense](LICENSE) covers the source code and documentation in this repository. The downloadable trading and market data DLLs [require separate licenses](https://thsapi.com/#license).

### Tonghuashun trading DLL

Your application loads `thsapi.dll` directly. In version 1.0.7.38 the DLL is about 18.6 MB (64-bit) or 17.9 MB (32-bit) after extraction. To run the demo, keep `xdDemo.exe`, `ths.xml` and `thsapi.dll` in the same directory.

- Current release 1.0.7.38 · [64-bit](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.38/thsapi_1.0.7.38_x64.zip) · [32-bit](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.38/thsapi_1.0.7.38_x32.zip). Includes the original functions and the Alloc API, including `FreeApiBuffer`, `QueryDataAlloc` and `SendOrderExAlloc`.
- Stable release 1.0.7.25 · [64-bit](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.25/thsapi_1.0.7.25_x64.zip) · [32-bit](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.25/thsapi_1.0.7.25_x32.zip). Also supports Alloc. Version 1.0.7.13 predates that API.

### Tongdaxin market data DLL

For L1, use port 7709 and prefix your account ID with `L1*`. The market data license covers L1 and extended data for US stocks, Hong Kong stocks and futures. Tongdaxin L2 access is separate.

- Version 1.0.7.0 · [64-bit (recommended)](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x64.zip) · [32-bit](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x32.zip)

### Python packages

For market data, connect to L1 once with `行情测试demo.exe` and install `tdxhq`. For trading, sign in once with `xdDemo.exe` using a brokerage or paper trading account and install `thsapi`.

**Install only the packages you need.** Run the first command for trading and the second for market data.

```bash
python -m pip install https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/thsapi-2.0.0-py3-none-any.whl
python -m pip install https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/tdxhq-2.0.0-py3-none-any.whl
```

**Download individual wheels**

- [Download thsapi](https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/thsapi-2.0.0-py3-none-any.whl)
- [Download tdxhq](https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/tdxhq-2.0.0-py3-none-any.whl)

From the download directory, run `pip install tdxhq-2.0.0-py3-none-any.whl` or `pip install thsapi-2.0.0-py3-none-any.whl`. Use `connect_from_prefs()` for market data and `login_from_prefs()` for trading.

## Latency

The [published benchmarks](https://thsapi.com/guide.html#speed) measure individual round trips for live brokerage calls and L1 market data requests. Results depend on your broker’s endpoint, network and computer.

| Operation | Single round trip |
| --- | ---: |
| Submit an order with `SendOrder` | 45 ms |
| Query cash with `QueryData(0)` | 38 ms |
| Query positions with `QueryData(1)` | 40 ms |
| Retrieve five-level quotes for 5,224 stocks, including decoding | 185 ms |

## Fetch quotes for multiple stocks

[Install the market data DLL and tdxhq](#installation) on Windows. Run `行情测试demo.exe` once to save your L1 connection settings. Update the DLL path below. This example requests two symbols in one call and matches quotes by symbol, so a missing price leaves the other rows in the right order.

```python
from datetime import datetime
from tdxhq import HqClient, HqField

codes = ["600519", "000001"]
with HqClient(dll_path=r"D:\hq\HqApi.dll") as api:
    api.connect_from_prefs(lane="L1").raise_for_status()
    quotes = api.quotes(codes).raise_for_status()
    refreshed = datetime.now().strftime("%H:%M:%S")

prices = {row.get(HqField.CODE): row.get(HqField.PRICE) for row in quotes.rows}
for code in codes:
    print(code, prices.get(code) or "No quote", "Local refresh", refreshed)
```

The local refresh time tells you when your computer received the response. Use the timestamp on each quote to check its age. If a refresh fails, flag cached prices as stale and show the error. See the [L1 quick start](行情/v2/python/01_l1_quick_start.py) for the connection sequence.

## Backtest a moving average crossover

Install pandas and the third-party [Backtesting.py](https://kernc.github.io/backtesting.py/) framework with `python -m pip install pandas backtesting`. This example runs without a trading account. Choose either synthetic prices or historical bars as your input.

<details>
<summary>Run offline with 30 synthetic daily bars</summary>

Run this snippet to create `data`. Skip the historical data step and go straight to the block starting with `fast =`. You can use this path without installing `tdxhq` or either DLL.

```python
import pandas as pd

dates = pd.bdate_range("2026-07-01", periods=30, name="Date")
close = pd.Series([10] * 20 + [11] * 3 + [9] * 7, index=dates)
data = pd.DataFrame({
    "Open": close - 0.25, "High": close + 1, "Low": close - 1,
    "Close": close, "Volume": 12345,
})
```

After the backtest, run `print(result["_trades"][["EntryTime", "EntryPrice", "ExitTime"]])`. Expect one completed trade, with entry at CNY 10.75 on July 30 and exit on August 6. The prices are fictitious and the dates follow a Monday-to-Friday calendar.

</details>

<details>
<summary>Fetch historical daily bars with a market data account</summary>

To use historical prices, follow the [batch quote example](#fetch-quotes-for-multiple-stocks) to set up L1. The code below requests 120 daily bars instead of the five in the [L1 quick start](行情/v2/python/01_l1_quick_start.py). It maps columns by name, sorts the rows by date and excludes the current Shanghai calendar day to avoid using a partial bar.

```python
import pandas as pd
from tdxhq import HqClient, Period

with HqClient(dll_path=r"D:\hq\HqApi.dll") as api:
    api.connect_from_prefs(lane="L1").raise_for_status()
    bars = api.bars("600519", period=Period.DAILY, count=120)
    bars.raise_for_status()

if not bars.rows:
    raise ValueError("No daily bars. Check the symbol and market data connection.")
raw = bars.to_df()
dates = pd.to_datetime(raw["time"], format="%Y%m%d")
cols = ["open", "high", "low", "close", "volume"]
data = raw[cols].apply(pd.to_numeric)
data.columns = ["Open", "High", "Low", "Close", "Volume"]
data.index = pd.DatetimeIndex(dates, name="Date")
data = data.sort_index()
if data.index.hasnans or data.index.has_duplicates or data.isna().any().any():
    raise ValueError("Check for missing dates, duplicate daily bars and empty fields.")
today = pd.Timestamp.now(tz="Asia/Shanghai").date()
data = data.loc[data.index.date < today].copy()
if len(data) < 21:
    raise ValueError("At least 21 completed daily bars are required.")
```

</details>

Run the following code with your chosen `data`. The first 20-day average is available on day 20. From day 21 onward, compare two consecutive closes. Enter when the 5-day average crosses above the 20-day average and exit when it crosses below.

```python
fast = data.Close.rolling(5).mean()
slow = data.Close.rolling(20).mean()
data["Enter"] = (fast > slow) & (fast.shift(1) <= slow.shift(1))
data["Exit"] = (fast < slow) & (fast.shift(1) >= slow.shift(1))

from backtesting import Backtest, Strategy

class Cross(Strategy):
    def init(self):
        pass

    def next(self):
        if self.position and self.data.Exit[-1]:
            self.position.close()
        elif not self.position and self.data.Enter[-1]:
            self.buy(size=100)

bt = Backtest(data, Cross, cash=500_000, commission=0.0003,
              trade_on_close=False)
result = bt.run()
print(result[["# Trades", "Return [%]", "Max. Drawdown [%]"]])
```

The backtest fills market orders at the next bar's open. It buys 100 shares at a time and charges 0.03% commission on each side. Check the price adjustment method, gaps due to trading suspensions and volume units. Allow for slippage, minimum commissions, stamp duty, price limits that prevent fills and A-share T+1 selling restrictions. To test order placement and cancellation, start with a [paper trading account](模拟账户.md).

## AI Skill

Use the included Skill to give a coding assistant the SDK conventions and function references.

1. Download [thsapi-skill.zip](https://thsapi.com/skill/thsapi-skill.zip) or use [skill/thsapi/](skill/thsapi/SKILL.md) in this repository.
2. Extract the files into a folder named `thsapi`. Import the folder into the skills directory of your assistant, such as Doubao, DeepSeek Harness or WorkBuddy.
3. Give the assistant the following prompt and specify which services you need.

```text
Read skill/thsapi/SKILL.md before integrating my project with the Tonghuashun trading API (thsapi.dll) or the Tongdaxin market data API (HqApi.dll). For Python, use the official packages and login_from_prefs() or connect_from_prefs(). Keep server addresses and passwords out of the code. For C++, C# or Java, call the DLLs directly. Before editing the code, ask me to connect to market data or sign in to my trading account once with the corresponding demo.
```

Find the function references in the Skill's `references/` directory. The [trading manual](https://thsapi.com/trade.html) and [market data manual](https://thsapi.com/hq.html) are in Chinese.

## Open-source MCP servers

The two local Model Context Protocol (MCP) servers expose trading and market data separately. With an MCP client such as Doubao, DeepSeek, OpenClaw, WorkBuddy, Codex or Claude, you can query holdings or request quotes in natural language.

Order submission is off by default. Once enabled, each order requires a preview and confirmation. Limits apply to both share count and order value. See the [MCP setup guide](mcp/README.md) in Chinese.

## FAQ

**Why can't my program find the DLL?** Put `thsapi.dll` or `HqApi.dll` in the application directory or set the full path. Verify the filename and check that the process and DLL are both 32-bit or both 64-bit.

**Why can sign-in take nearly 30 seconds?** The initial connection includes an authorization check. Reuse the returned `ClientID` for queries, orders and cancellations until you call `Logoff`.

**What if the broker reports an unknown account or an incorrect password?** Try the same account in the official Tonghuashun desktop client. If that also fails, contact your broker. Once the desktop login works, sign in through `xdDemo.exe` again before restarting your program.

**Can I use the trading API without QMT?** Yes. `thsapi.dll` connects directly to your broker’s trading server. Your broker and account permissions determine which instruments you can trade.

**What if this account type cannot trade the instrument?** Sign in to `xdDemo.exe` and check your shareholder account codes. One brokerage account can have several codes. Use the code for the relevant exchange, Shanghai or Shenzhen.

For cash, margin and Tonghuashun paper trading accounts, see the [account setup guide](https://thsapi.com/sim.html) or [local instructions](模拟账户.md), both in Chinese.

[Project website](https://thsapi.com/) · [Telegram @Thsapi](https://t.me/Thsapi)
