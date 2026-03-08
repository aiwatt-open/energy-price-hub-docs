# API Documentation

API documentation for the Energy Price Hub. Use these docs to query energy markets and price data.

## Document Index

| File        | Module | Description                    |
| ----------- | ------ | ------------------------------ |
| [market.md](market.md) | Market | Market list and detail         |
| [price.md](price.md)   | Price  | Price data list and detail     |

---

## Base URL

Paths in the docs are relative (e.g. `/config/markets`, `/prices`). Prepend your service base URL, for example:

```
http://localhost:8080/api/v1/config/markets
http://localhost:8080/api/v1/prices
```

Paths in the docs map to `/api/v1/xxx` in the actual URL.

---

## Request and Response

- **Request**: GET uses query parameters; path placeholders like `:id`, `:name`, `:code` must be replaced with actual values.
- **Response**: Success returns JSON; errors also return JSON (see Error Response below).

---

## Pagination

List endpoints (e.g. market list, region list, price list) return paginated data with these fields:

| Field        | Type  | Description              |
| ------------ | ----- | ------------------------ |
| items        | array | Data list for current page |
| total        | int   | Total record count       |
| page         | int   | Current page (1-based)   |
| page_size    | int   | Records per page         |
| total_pages  | int   | Total page count         |

Use `page` and `page_size` in the request, e.g. `?page=1&page_size=10`.

---

## Time Fields

| Field / Param                    | Format                        | Example                     |
| -------------------------------- | ----------------------------- | --------------------------- |
| start_time, end_time (query)     | int, Unix timestamp (seconds) | `1704067200`                |
| interval_start, interval_end, created_at, updated_at, publish_time | string, ISO 8601 datetime (UTC) | `"2024-01-01T00:00:00Z"` |

All time-related query parameters use Unix timestamps (seconds); time fields in responses use ISO 8601.

---

## Error Response

On failure, the API returns:

```json
{
  "code": 10001,
  "message": "invalid market"
}
```

| Field   | Description                |
| ------- | -------------------------- |
| code    | Error code for handling    |
| message | Human-readable error text  |

**Error code ranges**:

| Range        | Meaning                          |
| ------------ | --------------------------------- |
| 10001-10009  | Parameter or request format error |
| 20001-20002  | Resource not found (e.g. market)   |
| 30001-30002  | Business logic error (e.g. not found, already exists) |
| 99999        | Server internal error             |

Each endpoint’s error table lists the codes it may return.
