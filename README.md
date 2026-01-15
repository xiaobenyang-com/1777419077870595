# 股票数据接口服务 akshare-one-mcp

基于akshare-one的MCP服务器，提供中国股票市场数据的全面接口，包括历史数据、实时数据、新闻数据和财务报表等金融信息。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| get_hist_data | Get historical stock market data. 'eastmoney_direct' support all A,B,H shares |
| get_realtime_data | Get real-time stock market data. 'eastmoney_direct' support all A,B,H shares |
| get_news_data | Get stock-related news data. |
| get_balance_sheet | Get company balance sheet data. |
| get_income_statement | Get company income statement data. |
| get_cash_flow | Get company cash flow statement data. |
| get_inner_trade_data | Get company insider trading data. |
| get_financial_metrics | Get key financial metrics from the three major financial statements. |
| get_time_info | Get current time with ISO format, timestamp, and the last trading day. |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419077870595](https://mcp.xiaobenyang.com/inspector/1777419077870595)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419077870595](https://mcp.xiaobenyang.com/inspector/1777419077870595)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "股票数据接口服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419077870595/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "股票数据接口服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419077870595/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "股票数据接口服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419077870595",
          },
          "transport": "stdio"
        }
      }
}

```
