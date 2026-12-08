# CrossNow Website MCP Server

Remote MCP server for [CrossNow / 踏雪科技](https://www.crossnow.cn) — an AI CRM and agent-suite provider for the pharmaceutical industry.

远程端点 / Remote endpoint: `https://www.crossnow.cn/mcp/` (Streamable HTTP)

## Tools（中英双语 / Bilingual）

| Tool | 说明 |
|---|---|
| `get_company_info` | 公司概况（定位/口号/联系方式/客户）/ Company profile |
| `list_products` | 产品清单摘要 / Product summaries |
| `get_product` | 单产品详情，slug: `crossnow` `zhuoying` `croport` `crossdata` `summer-ai` / Full product details |
| `list_pages` | 官网导航 / Site navigation |

## 其他机器接口 / Other machine interfaces

- Product catalog JSON: `https://www.crossnow.cn/api/v1/catalog`（`?lang=zh|en`）
- llms.txt（中文）: `https://www.crossnow.cn/llms.txt`
- llms-en.txt（English）: `https://www.crossnow.cn/llms-en.txt`
