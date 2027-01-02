**简体中文** · [English](README_en.md)

# thsapi · 股票交易接口与股票行情数据接口

**接入 A 股交易，一个 DLL 就够了。** 无需专门开通 QMT，也不用启动同花顺客户端。

同花顺交易接口 `thsapi.dll` 不到 20 MB。在 Windows 上，用 Python、C++、C# 或 Java 调用它，就能直连券商，查持仓、下单、撤单。

[![Windows](https://img.shields.io/badge/Windows-10%2F11%2FServer-0078D4)](https://thsapi.com/)
[![Language](https://img.shields.io/badge/Language-Python%20%7C%20C%2B%2B%20%7C%20C%23%20%7C%20Java-3776AB)](https://thsapi.com/python.html)
[![下单单次实测 45 毫秒](https://img.shields.io/badge/单次下单往返-45ms-2EA44F)](#速度)
[![MCP](https://img.shields.io/badge/MCP-开源-6E40C9)](#mcp开源)
[![Skill](https://img.shields.io/badge/AI-Skill-0B7A75)](#ai-skill)
[![License](https://img.shields.io/badge/示例许可-Unlicense-lightgrey)](LICENSE)

- **模拟盘开箱即用。** [下载解压](#安装)后打开 `xdDemo.exe`，选择「模拟炒股」登录。不写代码也能下单、撤单、查成交。有了策略，再用[模拟盘验证下单逻辑](#模拟盘快速开始)。
- **毫秒级下单。** 实盘测试中，`SendOrder` [单次往返 45 毫秒](#速度)。计时从提交委托到接口返回，实际成交时间取决于市场撮合。
- **A 股行情可单独接入。** 用通达信行情接口 `HqApi.dll` [批量查行情](#批量获取自选股行情)，获取五档盘口、分时和 K 线。已有通达信 L2 权限，还能查[逐笔成交和逐笔委托](HQ_API.md#l2-逐笔成交与逐笔委托)。

[下载与安装](#安装) · [模拟盘快速开始](#模拟盘快速开始) · [功能](#功能) · [批量查行情](#批量获取自选股行情) · [均线回测](#a股交易策略从日线数据到均线回测) · [AI Skill](#ai-skill) · [MCP](#mcp开源) · [官网](https://thsapi.com/)

| 用途 | 接口与 Python 包 | 快速示例 |
| --- | --- | --- |
| 查资金、持仓、委托和成交，下单、撤单 | 同花顺交易接口 `thsapi.dll` · `thsapi` | [Python](交易/v2/python/01_quick_query.py) · [C++](交易/v2/cpp/01_quick_query.cpp) · [C#](交易/v2/csharp/01_quick_query.cs) · [Java](交易/v2/java/QuickQuery.java) |
| 批量查 A股行情、五档盘口、分时和 K 线 | 通达信行情接口 `HqApi.dll` · `tdxhq` | [Python](行情/v2/python/01_l1_quick_start.py) · [C++](行情/v2/cpp/01_l1_quick_start.cpp) · [C#](行情/v2/csharp/01_l1_quick_start.cs) · [Java](行情/v2/java/L1QuickStart.java) |

## 模拟盘快速开始

还没写好策略，可以先用 Demo 熟悉委托流程。有了自己的股票策略，再用模拟盘检查程序有没有漏单或重复下单。

1. [下载并解压交易测试包](#安装)，直接打开 `xdDemo.exe`。只用 Demo 时无需安装 Python。
2. 券商选择「模拟炒股」，用手机号、同花顺账户或股东账户登录，资金账号留空。详见[模拟账户注册与填写说明](模拟账户.md#同花顺模拟账户)。

### 示例（Python）

**不用把密码写进代码。** 在 Demo 中保存模拟账户的登录配置，安装 [Python 交易包 `thsapi`](#python-包)，确保 Python 和 DLL 位数一致。把下面的路径换成你的解压路径。

`login_from_prefs()` 默认读取上次保存的账户，运行前请确认选中的是模拟盘。

**下面的代码只查可用资金和持仓，不会发出委托。**

```python
from thsapi import Client, Field, QueryCategory

with Client(r"D:\ths\thsapi.dll") as api:
    api.login_from_prefs().raise_for_status()
    fund = api.query(QueryCategory.FUND).raise_for_status()
    positions = api.query(QueryCategory.POSITIONS).raise_for_status()

    cash = fund.rows[0].get(Field.AVAILABLE_CASH) if fund.rows else None
    print("可用资金", cash if cash is not None else "未返回")
    print("持仓条数", len(positions.rows))
```

把输出和 Demo 里的余额、持仓对照一下。空仓时显示 0 条持仓是正常的。`login_prefs.json` 含登录凭据，请保存在本机，不要分享或提交到仓库。

### 策略发出信号后，怎么知道订单有没有成交？

确认当前账户是模拟盘后，可以让策略触发一次委托，也可以先手动提交一笔模拟委托。在上面的 `with` 代码块里，用 `api.query(QueryCategory.ORDERS)` 查询当日委托。换一个查询类别，就能继续核对成交和撤单。

| 想验证什么 | 在程序里怎么查 |
| --- | --- |
| 信号触发一次，是否只下了一单？ | 查当日委托 `QueryCategory.ORDERS`，按时间、代码、方向和数量找到对应记录，核对合同编号。 |
| 下单接口已返回，实际成交了多少？ | 查当日成交 `QueryCategory.TRADES`，核对分笔成交，再查持仓变化。 |
| 部分成交后，剩下的还能撤吗？ | 查可撤单 `QueryCategory.CANCELABLE`。委托仍可撤时按合同编号撤单，再查委托状态和最终成交量。 |

模拟盘可以验证程序的下单逻辑。实盘的成交价格和速度可能不同，接入前请向券商确认账户权限和程序化交易要求。想先用历史数据验证想法，可以试试[离线均线回测](#a股交易策略从日线数据到均线回测)。

## 功能

- **A股交易接口** · `thsapi.dll` 支持普通账户和融资融券，可同时登录多个账户。查询资金、持仓、委托和成交，提交或撤销委托。券商支持时可接收成交回报推送，否则可轮询查询。
- **行情 API** · 做自选股实时监控，可以用 L1 [批量查价](#批量获取自选股行情)，获取五档盘口、分笔成交、分时和 K 线。扩展行情覆盖美股、港股和期货。
- **A 股 L2 行情** · 用已开通通达信 L2 的账号连接 L2 站点，可查十档盘口、买卖队列、逐笔成交（Tick）和逐笔委托。详见 [Python 与 DLL 接口对照](HQ_API.md#l2-逐笔成交与逐笔委托)。
- **其他交易业务** · 支持新股申购、场内基金和银证转账。可用功能取决于券商与账户权限，详见[交易文档](https://thsapi.com/trade.html)。
- **Python 接入** · `thsapi` 和 `tdxhq` 分别封装交易和行情 DLL，负责读取本地登录配置和释放返回结果占用的内存。
- **AI 工具** · 用 [AI Skill](#ai-skill) 辅助接入量化交易接口，或通过[开源 MCP](#mcp开源) 查询持仓和行情。MCP 下单默认关闭。

**找同花顺行情，能直接用交易接口查价吗？** 可以。`GetQuotes` 接受多只代码，内部逐只查询。需要批量五档、分时和 K 线时，见[通达信行情文档](HQ_API.md)。

**找通达信交易接口，应该看哪个示例？** 本仓库的[下单和撤单示例](交易/)调用同花顺交易库 `thsapi.dll`。简介中的 tdxapi 指[通达信行情接口](行情/)，调用 `HqApi.dll` 查询行情。已有行情源时可以单独接入交易库。

## 安装

测试包通过 GitHub Releases 分发，优先选择 64 位版本，DLL 位数要和程序一致。仓库内的示例代码和文档遵循 [Unlicense](LICENSE)。另行下载的交易和行情 DLL 分别授权，详见[官网授权说明](https://thsapi.com/#license)。

### 交易 DLL（同花顺交易接口 `thsapi.dll`）

`thsapi.dll` 1.0.7.38 解压后约 18.6 MB（64 位）或 17.9 MB（32 位）。自己接入时，程序直接加载 DLL。运行 Demo 时，请把 `xdDemo.exe`、`ths.xml` 和 `thsapi.dll` 放在同一目录。

- 最新版 1.0.7.38：[64 位](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.38/thsapi_1.0.7.38_x64.zip) · [32 位](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.38/thsapi_1.0.7.38_x32.zip)。这份 DLL 同时有原函数和 Alloc（`FreeApiBuffer`、`QueryDataAlloc`、`SendOrderExAlloc`）。
- 稳定版 1.0.7.25：[64 位](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.25/thsapi_1.0.7.25_x64.zip) · [32 位](https://github.com/jyApiZx/thsapi/releases/download/v1.0.7.25/thsapi_1.0.7.25_x32.zip)。同样有 Alloc。旧的 1.0.7.13 没有 Alloc。

### 行情 DLL（通达信行情接口 `HqApi.dll`）

L1 端口 7709，账号写成 `L1*账号`。行情授权包含 L1 和扩展行情（美股、港股、期货）。通达信 L2 权限需单独开通。

- 1.0.7.0：[64 位（推荐）](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x64.zip) · [32 位](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x32.zip)

### Python 包

只看行情时，用 `行情测试demo.exe` 连接 L1，再单独安装 `tdxhq`。需要交易时，用 `xdDemo.exe` 登录券商或模拟账户，安装 `thsapi`。两个包均通过 Release 分发。

第一行安装交易包，第二行安装行情包，按需执行。

```bash
python -m pip install https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/thsapi-2.0.0-py3-none-any.whl
python -m pip install https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/tdxhq-2.0.0-py3-none-any.whl
```

**也可以先下载 wheel**

- [下载 thsapi](https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/thsapi-2.0.0-py3-none-any.whl)
- [下载 tdxhq](https://github.com/jyApiZx/thsapi/releases/download/python-2.0.0/tdxhq-2.0.0-py3-none-any.whl)

在下载目录执行 `pip install tdxhq-2.0.0-py3-none-any.whl` 或 `pip install thsapi-2.0.0-py3-none-any.whl`。用 `connect_from_prefs()` 连接行情，`login_from_prefs()` 登录交易。

## 速度

[官网测试记录](https://thsapi.com/guide.html#speed)采用单次调用的往返耗时。交易接口在实盘环境测试，行情接口连接 L1 站点。下表的数据仅供参考，实际速度随券商站点、网络和本机环境变化。

| 操作 | 单次实测 |
| --- | ---: |
| 提交委托 `SendOrder` | 45 毫秒 |
| 查询资金 `QueryData(0)` | 38 毫秒 |
| 查询持仓 `QueryData(1)` | 40 毫秒 |
| 批量获取 5,224 只股票的五档行情，含解码 | 185 毫秒 |

## 批量获取自选股行情

在 Windows 上[安装行情 DLL 和 tdxhq](#安装)，用 `行情测试demo.exe` 连接一次 L1。把下方路径改成自己的解压路径。一次请求传入多只自选股，按证券代码匹配结果，缺少报价时保留这一行。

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
    print(code, prices.get(code) or "暂无报价", "本地刷新", refreshed)
```

本地刷新时间只记录请求返回的时刻。连续刷新时，查询失败应提示失败并标记旧数据，不能把缓存价格当作新行情。完整接入流程见 [L1 示例](行情/v2/python/01_l1_quick_start.py)。

## A股交易策略：从日线数据到均线回测

本例用第三方回测框架 [Backtesting.py](https://kernc.github.io/backtesting.py/) 验证均线交叉策略。先用 `python -m pip install pandas backtesting` 安装本例所用的工具。下面的 Python 量化交易示例不登录交易账户。

<details>
<summary>没有行情账号？用 30 根模拟日线离线跑一次</summary>

运行这段代码生成 `data`，然后跳过行情接入，直接运行下面以 `fast =` 开头的均线回测代码。无需安装 `tdxhq` 或 DLL。

```python
import pandas as pd

dates = pd.bdate_range("2026-07-01", periods=30, name="Date")
close = pd.Series([10] * 20 + [11] * 3 + [9] * 7, index=dates)
data = pd.DataFrame({
    "Open": close - 0.25, "High": close + 1, "Low": close - 1,
    "Close": close, "Volume": 12345,
})
```

预期完成 1 笔交易。可以用 `print(result["_trades"][["EntryTime", "EntryPrice", "ExitTime"]])` 核对 7 月 30 日以 10.75 元模拟买入、8 月 6 日平仓。价格为虚构数据，日期按周一至周五生成。

</details>

<details>
<summary>用自己的行情账号获取历史日线</summary>

使用历史行情时，先按[行情示例](#批量获取自选股行情)配置 L1，将 [L1 示例](行情/v2/python/01_l1_quick_start.py)的 5 根日线改为 120 根。`tdxhq` 返回的 A股数据按字段名取列，转成按日期升序排列的数值表。为避开盘中尚未收盘的日线，示例始终排除上海时间当天的数据。

```python
import pandas as pd
from tdxhq import HqClient, Period

with HqClient(dll_path=r"D:\hq\HqApi.dll") as api:
    api.connect_from_prefs(lane="L1").raise_for_status()
    bars = api.bars("600519", period=Period.DAILY, count=120)
    bars.raise_for_status()

if not bars.rows:
    raise ValueError("没有日线，请检查代码和行情连接")
raw = bars.to_df()
dates = pd.to_datetime(raw["time"], format="%Y%m%d")
cols = ["open", "high", "low", "close", "volume"]
data = raw[cols].apply(pd.to_numeric)
data.columns = ["Open", "High", "Low", "Close", "Volume"]
data.index = pd.DatetimeIndex(dates, name="Date")
data = data.sort_index()
if data.index.hasnans or data.index.has_duplicates or data.isna().any().any():
    raise ValueError("请检查日期、重复日线和缺失字段")
today = pd.Timestamp.now(tz="Asia/Shanghai").date()
data = data.loc[data.index.date < today].copy()
if len(data) < 21:
    raise ValueError("至少需要 21 根已收盘的日线")
```

</details>

选好上面任一数据来源并生成 `data` 后，运行下面的代码。第 20 根日线才有第一个 20 日均值，第 21 根起才能比较前后两天。收盘时，5 日均线上穿 20 日均线发出买入信号，下穿发出平仓信号。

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

市价单按下一根日线开盘价模拟成交。示例每次买入 100 股，买卖各计万分之三的佣金。回测前要核对价格复权口径、停牌缺口和成交量单位，另行考虑滑点、最低佣金、印花税、涨跌停无法成交和 T+1 限制。验证委托和撤单流程可先用[模拟账户](模拟账户.md)。

## AI Skill

用 AI 辅助写代码时，可以把 SDK 用法和接口说明一起交给编程助手。

1. 下载 [thsapi-skill.zip](https://thsapi.com/skill/thsapi-skill.zip)，或直接用仓库里的 [skill/thsapi/](skill/thsapi/SKILL.md)。
2. 解压成名为 `thsapi` 的文件夹，导入豆包、DeepSeek Harness、WorkBuddy 等 AI 的「技能 / Skill」目录。
3. 对话里提到交易或行情接入时，把下面这段话发给 AI：

```text
帮我把项目接到 thsapi（同花顺交易接口）和 HqApi.dll（通达信行情接口）。先读 skill/thsapi/SKILL.md。Python 用官方包，必须 login_from_prefs() / connect_from_prefs()，不要手填地址和密码。C++、C#、Java 直接调 DLL。先让我用对应的 Demo 连接行情或登录交易账户，再改代码。
```

完整函数说明在 Skill 的 `references/` 里，也可以看 [交易文档](https://thsapi.com/trade.html) 和 [行情文档](https://thsapi.com/hq.html)。

## MCP（开源）

交易和行情各有一个开源的本地 MCP 服务。可以用豆包、DeepSeek、OpenClaw、WorkBuddy、Codex、Claude 等支持 MCP 的 AI 客户端查询持仓或行情。

下单默认关闭。每笔先预览，你确认后才提交，单笔数量和金额有上限。用法见 [mcp/README.md](mcp/README.md)。

## 常见问题

**找不到 DLL。** 把 `thsapi.dll` 或 `HqApi.dll` 放在程序目录，确认代码中的路径和文件名与实际文件一致，32/64 位要和程序一致。

**登录要将近 30 秒。** 接口登录时要做一次鉴权，所以这一步会慢。登录成功后得到 `ClientID`。只要没有 `Logoff`，查询、下单、撤单都用这个 `ClientID`，不用每次重新登录。

**登录提示证券账户不存在或密码错误。** 接口运行时无需启动同花顺。排查登录问题时，可以用同一账户在同花顺电脑版试登一次。如果客户端也登录不了，请向所属券商确认。客户端正常后，再用测试包里的 `xdDemo.exe` 登录一次，然后跑自己的程序。

**没有开通 QMT，可以接入吗？** 可以。`thsapi.dll` 直接连接券商交易服务器，不依赖 QMT。具体可交易的品种和权限取决于你的券商与账户。

**下单返回该账户类别不允许委托该类品种。** 先打开 `xdDemo.exe` 登录并查询股东代码。一个账户常有多个股东代码，上海和深圳要分开填。

联系 [Telegram：@Thsapi](https://t.me/Thsapi)。账户怎么填分三种：普通账户、信用账户（融资融券）、同花顺模拟账户，见 [账户怎么填](https://thsapi.com/sim.html)，仓库里也有 [模拟账户.md](模拟账户.md)。

项目主页：[thsapi.com](https://thsapi.com/)
