# Energy Price Hub API Docs

[English](en/) | [简体中文](cn/)

API documentation for the Energy Price Hub. Query energy markets and price data.

## Quick Links

| Module   | English                 | 中文                  |
| -------- | ----------------------- | --------------------- |
| Market   | [en/market.md](en/market.md) | [cn/market.md](cn/market.md) |
| Price    | [en/price.md](en/price.md)   | [cn/price.md](cn/price.md)   |

---

## Overview

- **Base path**: Paths in docs map to `/api/v1/xxx`.
- **Pagination**: List endpoints use `page` and `page_size`; response includes `items`, `total`, `page`, `page_size`, `total_pages`.
- **Time**: Query params use Unix timestamp (seconds); response time fields use ISO 8601 (UTC).
- **Errors**: JSON with `code` and `message`.

See [en/](en/) or [cn/](cn/) for full documentation.
