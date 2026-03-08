[[_TOC_]]

# Price

## GET /prices

- Description: Query price data list

- Request

 - Query params

 | Param       | Type   | Required | Description                 | Unit     | Range / Options | Example     |
 | :---------: | :----: | :------: | :-------------------------: | :------: | :-------------: | :---------: |
 | market      | string | no       | Market code                 | -        | nordpool, jepx, pjm, etc. | "nordpool"  |
 | region      | string | no       | Region code                 | -        | e.g. NO1, JP-TO | "NO1"        |
 | market_type | string | no       | Market type                 | -        | DA, RT, SETTLEMENT, INTRADAY, CAPACITY | "DA" |
 | start_time  | int64  | no       | Start time                  | Unix sec | >= 0            | 1704067200  |
 | end_time    | int64  | no       | End time                    | Unix sec | >= start_time   | 1704153600  |
 | sort_by     | string | no       | Sort field                  | -        | interval_start, interval_end, price, etc.; default interval_start | interval_start |
 | order       | string | no       | Sort order                  | -        | asc, desc; default asc | asc  |
 | page        | int    | no       | Page number                 | -        | From 1, default 1 | 1    |
 | page_size   | int    | no       | Page size                   | -        | 1-1000, default 100 | 100 |

 Timestamps: `start_time` and `end_time` are Unix (seconds). e.g. 1704067200 = 2024-01-01T00:00:00Z, 1704153600 = 2024-01-02T00:00:00Z.

- Response

 - Data type: json

 | Param       | Type   | Required | Description    | Example |
 | :---:       | :---:  | :------: | :------------: | :-----: |
 | items       | array  | yes      | Data list      | -       |
 | total       | int    | yes      | Total count    | 100     |
 | page        | int    | yes      | Current page   | 1       |
 | page_size   | int    | yes      | Page size      | 100     |
 | total_pages | int    | yes      | Total pages    | 1       |

 items fields:

 | Param          | Type   | Required | Description           | Unit/Format  | Example                          |
 | :------------: | :----: | :------: | :--------------------: | :----------: | :------------------------------: |
 | id             | string | yes      | Price data ID          | -            | "nordpool-NO1-DA-1234567890"      |
 | market         | string | yes      | Market code            | -            | "nordpool"                       |
 | region         | string | yes      | Region code            | -            | "NO1"                            |
 | node           | string | no       | Node code              | -            | "NODE-001"                       |
 | market_type    | string | yes      | Market type            | -            | "DA"                             |
 | energy_type    | string | no       | Energy type            | -            | "ELECTRICITY"                    |
 | granularity    | string | no       | Time granularity       | -            | "60m"                            |
 | revision       | int    | no       | Revision               | >= 0         | 1                                |
 | source         | string | no       | Source                 | -            | "https://www.nordpoolgroup.com/"  |
 | interval_start | string | yes      | Interval start         | RFC3339 UTC  | "2024-01-01T00:00:00Z"            |
 | interval_end   | string | yes      | Interval end           | RFC3339 UTC  | "2024-01-01T01:00:00Z"            |
 | publish_time   | string | yes      | Publish time           | RFC3339 UTC  | "2023-12-31T22:00:00Z"            |
 | price          | float64| yes      | Price                  | see unit     | 50.5                             |
 | currency       | string | yes      | Currency               | -            | "EUR"                            |
 | unit           | string | yes      | Price unit             | -            | "EUR/MWh"                        |
 | volume         | float64| no       | Volume                 | MWh          | 1000.5                           |
 | metadata       | object | no       | Metadata               | -            | {"source": "nordpool"}           |
 | created_at     | string | yes      | Created at             | RFC3339 UTC  | "2024-01-01T00:00:00Z"            |
 | updated_at     | string | yes      | Updated at             | RFC3339 UTC  | "2024-01-01T00:00:00Z"            |

 - Example

    ```json
    {
      "items": [
        {
          "id": "nordpool-NO1-DA-1234567890",
          "market": "nordpool",
          "region": "NO1",
          "market_type": "DA",
          "energy_type": "ELECTRICITY",
          "granularity": "60m",
          "revision": 1,
          "source": "https://www.nordpoolgroup.com/",
          "interval_start": "2024-01-01T00:00:00Z",
          "interval_end": "2024-01-01T01:00:00Z",
          "publish_time": "2023-12-31T22:00:00Z",
          "price": 50.5,
          "currency": "EUR",
          "unit": "EUR/MWh",
          "created_at": "2024-01-01T00:00:00Z",
          "updated_at": "2024-01-01T00:00:00Z"
        }
      ],
      "total": 100,
      "page": 1,
      "page_size": 100,
      "total_pages": 1
    }
    ```

- Error codes

 | HTTP Status | Code  | Message                    |
 | :---------: | :---: | :------------------------: |
 | 400         | 10001 | Invalid market             |
 | 400         | 10002 | Invalid region             |
 | 400         | 10003 | Invalid market type        |
 | 400         | 10004 | Invalid interval start     |
 | 400         | 10005 | Invalid interval end       |
 | 400         | 10006 | Invalid time range         |
 | 500         | 99999 | Internal server error      |

---

## GET /prices/:id

- Description: Get price data detail

- Request

 - Path params

 | Param | Type   | Required | Description    | Example                          |
 | :---: | :----: | :------: | :-------------: | :------------------------------: |
 | id    | string | yes      | Price data ID  | "nordpool-NO1-DA-1234567890"     |

- Response

 - Data type: json

 | Param | Type   | Required | Description     | Example |
 | :---: | :----: | :------: | :-------------: | :-----: |
 | data  | object | yes      | Price data object | -     |

 data has the same fields as each item in GET /prices items (id, market, region, node, market_type, energy_type, granularity, revision, source, interval_start, interval_end, publish_time, price, currency, unit, volume, metadata, created_at, updated_at).

 - Example

    ```json
    {
      "data": {
        "id": "nordpool-NO1-DA-1234567890",
        "market": "nordpool",
        "region": "NO1",
        "market_type": "DA",
        "energy_type": "ELECTRICITY",
        "granularity": "60m",
        "revision": 1,
        "source": "https://www.nordpoolgroup.com/",
        "interval_start": "2024-01-01T00:00:00Z",
        "interval_end": "2024-01-01T01:00:00Z",
        "publish_time": "2023-12-31T22:00:00Z",
        "price": 50.5,
        "currency": "EUR",
        "unit": "EUR/MWh",
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-01T00:00:00Z"
      }
    }
    ```

- Error codes

 | HTTP Status | Code  | Message                   |
 | :---------: | :---: | :-----------------------: |
 | 404         | 30001 | Resource not found        |
 | 500         | 99999 | Internal server error     |
