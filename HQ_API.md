# 通达信行情接口

字段、参数和返回列以官网为准：[行情文档](https://thsapi.com/hq.html)（Alloc：[行情文档 #alloc](https://thsapi.com/hq.html#alloc)）。

给 AI 用的简表在 [skill/thsapi/references/hq-v2-and-classic.md](skill/thsapi/references/hq-v2-and-classic.md)。Python 用 `tdxhq`，见 [skill/thsapi/references/python-sdk.md](skill/thsapi/references/python-sdk.md)。

下载 1.0.7.0：[64 位](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x64.zip) · [32 位](https://github.com/jyApiZx/thsapi/releases/download/hqapi-1.0.7.0/hqapi_1.0.7.0_x32.zip)。L1 端口 7709，账号写成 `L1*账号`。扩展行情含美股、港股、期货。

## L2 逐笔成交与逐笔委托

查询 A 股五档盘口、分时、K 线或分笔成交，用 L1 即可。先跑 [L1 示例](行情/v2/python/01_l1_quick_start.py)查询现价和日线。需要逐笔成交或逐笔委托时，请用已开通通达信 L2 权限的账号连接 L2 站点。L2 登录时直接填账号，不加前缀。

| 想查什么 | Python · `tdxhq` | 原生接口 · `HqApi.dll` |
| --- | --- | --- |
| 逐笔成交的时间、价格和成交量 | `detail_transactions()` | `TdxHq_GetDetailTransactionData` |
| 逐笔委托的时间、价格和股数 | `detail_orders()` | `TdxHq_GetDetailOrderData` |
| 买卖十档的价格和数量 | `quotes10()` | `TdxHq_GetSecurityQuotes10` |
| 买卖队列 | `buy_sell_queue()` | `TdxHq_GetBuySellQueue` |

用行情 Demo 保存 L2 连接配置后，Python 通过 `api.connect_from_prefs(lane="L2")` 连接。连接成功后，调用 `api.detail_transactions("600519", count=20)` 查逐笔成交，或调用 `api.detail_orders("600519", count=20)` 查逐笔委托。参数和返回字段见 [C++ 示例](行情/cpp/Demo.cpp)与[行情文档](https://thsapi.com/hq.html#s4-8)。

想确认自己的委托是否成交，请用[交易接口查询当日委托和成交](README.md#模拟盘快速开始)。查询自己的订单状态无需 L2 行情权限。
