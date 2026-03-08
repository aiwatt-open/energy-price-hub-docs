[[_TOC_]]

# 价格模块

## GET /prices

- 描述：查询价格数据列表

- 请求

  - Query参数

    | 参数        | 类型   | 是否必填 | 描述                 | 单位   | 范围/可选值 | 样例           |
    | :---:       | :---:  | :------: | :---:                | :---:  | :---:       | :---:          |
    | market      | string | 否       | 市场标识             | -      | nordpool, jepx, pjm 等 | "nordpool"  |
    | region      | string | 否       | 区域标识             | -      | 市场区域代码（如 NO1, JP-TO） | "NO1"   |
    | market_type | string | 否       | 市场类型             | -      | DA, RT, SETTLEMENT, INTRADAY, CAPACITY | "DA" |
    | start_time  | int64  | 否       | 开始时间             | Unix 秒 | >= 0      | 1704067200     |
    | end_time    | int64  | 否       | 结束时间             | Unix 秒 | >= start_time | 1704153600  |
    | sort_by     | string | 否       | 排序字段             | -      | interval_start, interval_end, price 等；默认 interval_start | interval_start |
    | order       | string | 否       | 排序方向             | -      | asc, desc；默认 asc | asc  |
    | page        | int    | 否       | 页码                 | -      | 从 1 开始，默认 1 | 1    |
    | page_size   | int    | 否       | 每页记录数           | 条     | 1-1000，默认 100 | 100  |

    时间戳说明：`start_time`、`end_time` 为 Unix 时间戳（秒）。例如 1704067200 = 2024-01-01T00:00:00Z，1704153600 = 2024-01-02T00:00:00Z。

- 响应

  - 数据类型：json

    | 参数        | 类型   | 是否必填 | 描述         | 样例 |
    | :---:       | :---:  | :------: | :---:        | :---: |
    | items       | array  | 是       | 数据列表     | -     |
    | total       | int    | 是       | 总记录数     | 100   |
    | page        | int    | 是       | 当前页码     | 1     |
    | page_size   | int    | 是       | 每页记录数   | 100   |
    | total_pages | int    | 是       | 总页数       | 1     |

    items 每项字段：

    | 参数           | 类型    | 是否必填 | 描述               | 单位/格式    | 样例                          |
    | :---:          | :---:   | :------: | :---:              | :---:        | :---:                         |
    | id             | string  | 是       | 价格数据唯一标识   | -            | "nordpool-NO1-DA-1234567890"   |
    | market         | string  | 是       | 市场标识           | -            | "nordpool"                    |
    | region         | string  | 是       | 区域标识           | -            | "NO1"                         |
    | node           | string  | 否       | 节点标识           | -            | "NODE-001"                    |
    | market_type    | string  | 是       | 市场类型           | -            | "DA"                          |
    | energy_type    | string  | 否       | 能源类型           | -            | "ELECTRICITY"                 |
    | granularity    | string  | 否       | 时间颗粒度         | -            | "60m"                         |
    | revision       | int     | 否       | 数据版本号         | >= 0         | 1                             |
    | source         | string  | 否       | 原始数据来源       | -            | "https://www.nordpoolgroup.com/" |
    | interval_start | string  | 是       | 价格区间开始时间   | RFC3339(UTC) | "2024-01-01T00:00:00Z"         |
    | interval_end   | string  | 是       | 价格区间结束时间   | RFC3339(UTC) | "2024-01-01T01:00:00Z"         |
    | publish_time   | string  | 是       | 数据发布时间       | RFC3339(UTC) | "2023-12-31T22:00:00Z"         |
    | price          | float64 | 是       | 价格值             | 见 unit      | 50.5                          |
    | currency       | string  | 是       | 币种               | -            | "EUR"                         |
    | unit           | string  | 是       | 价格单位           | -            | "EUR/MWh"                     |
    | volume         | float64 | 否       | 交易量             | MWh          | 1000.5                        |
    | metadata       | object  | 否       | 元数据             | -            | {"source": "nordpool"}        |
    | created_at     | string  | 是       | 数据创建时间       | RFC3339(UTC) | "2024-01-01T00:00:00Z"         |
    | updated_at     | string  | 是       | 数据更新时间       | RFC3339(UTC) | "2024-01-01T00:00:00Z"         |

  - 样例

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

- 错误码

  | HTTP状态码 | 错误码 | 描述               | 说明         |
  | :----:     | :--:   | :--:               | ----         |
  | 400        | 10001  | 无效的市场         | 市场参数错误 |
  | 400        | 10002  | 无效的区域         | 区域参数错误 |
  | 400        | 10003  | 无效的市场类型     | 市场类型参数错误 |
  | 400        | 10004  | 无效的区间开始时间 | 时间参数错误 |
  | 400        | 10005  | 无效的区间结束时间 | 时间参数错误 |
  | 400        | 10006  | 无效的时间区间     | 时间范围错误 |
  | 500        | 99999  | 内部错误           | 服务器内部错误 |

---

## GET /prices/:id

- 描述：获取价格数据详情

- 请求

  - Uri参数

    | 参数 | 类型   | 是否必填 | 描述               | 样例                          |
    | :---: | :---: | :------: | :---:              | :---:                         |
    | id    | string | 是      | 价格数据唯一标识   | "nordpool-NO1-DA-1234567890"   |

- 响应

  - 数据类型：json

    | 参数 | 类型   | 是否必填 | 描述         | 样例   |
    | :---: | :---: | :------: | :---:        | :---:  |
    | data  | object | 是      | 价格数据对象 | 见下方  |

    data 字段与 [GET /prices](#get-prices) 的 items 每项相同（id、market、region、node、market_type、energy_type、granularity、revision、source、interval_start、interval_end、publish_time、price、currency、unit、volume、metadata、created_at、updated_at）。

  - 样例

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

- 错误码

  | HTTP状态码 | 错误码 | 描述     | 说明           |
  | :----:     | :--:   | :--:     | ----           |
  | 404        | 30001  | 资源未找到 | 价格数据 ID 无效 |
  | 500        | 99999  | 内部错误   | 服务器内部错误   |
