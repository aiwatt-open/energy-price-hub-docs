[[_TOC_]]

# Market

## GET /config/markets

- Description: Get market list

- Request

 - Query params

 | Param     | Type | Required | Description                    | Example |
 | :-------: | :--: | :------: | :----------------------------: | :-----: |
 | page      | int  | no       | Page number, from 1, default 1 | 1       |
 | page_size | int  | no       | Page size, default 100, max 500 | 100   |

- Response

 - Data type: json

 | Param       | Type   | Required | Description    | Example |
 | :---------: | :----: | :------: | :------------: | :-----: |
 | items       | array  | yes      | Data list      | -       |
 | total       | int    | yes      | Total count    | 100     |
 | page        | int    | yes      | Current page   | 1       |
 | page_size   | int    | yes      | Page size      | 100     |
 | total_pages | int    | yes      | Total pages    | 1       |

 items fields:

 | Param       | Type   | Required | Description         | Example     |
 | :---------: | :----: | :------: | :-----------------: | :---------: |
 | id          | uint   | yes      | Primary key         | 1           |
 | code        | string | yes      | Market code (unique) | "nordpool"  |
 | name        | string | yes      | Display name         | "Nord Pool" |
 | description | string | no       | Description          | ""          |
 | source_url  | string | no       | Source URL           | ""          |
 | has_adapter | bool   | yes      | Has adapter          | true        |
 | currency    | string | no       | Default currency     | "EUR"       |
 | unit        | string | no       | Default price unit   | "EUR/MWh"   |
 | enabled     | bool   | yes      | Enabled              | true        |
 | sort_order  | int    | no       | Sort order           | 0           |

- Error codes

 | HTTP Status | Code  | Message                |
 | :---------: | :---: | :--------------------: |
 | 500         | 99999 | Internal server error  |

---

## GET /config/markets/:id

- Description: Get market by ID

- Request

 - Path params

 | Param | Type | Required | Description    | Range  | Example |
 | :---: | :--: | :------: | :-------------: | :---: | :-----: |
 | id    | uint | yes      | Market ID       | (0,+∞)| 1       |

- Response

 - Data type: json (single market object, same fields as GET /config/markets items)

- Error codes

 | HTTP Status | Code  | Message             |
 | :---------: | :---: | :-----------------: |
 | 404         | 30001 | Resource not found  |
 | 500         | 99999 | Internal server error |

---

## GET /config/markets/code/:code

- Description: Get market by code

- Request

 - Path params

 | Param | Type   | Required | Description  | Example     |
 | :---: | :----: | :------: | :----------: | :---------: |
 | code  | string | yes      | Market code  | "nordpool"  |

- Response

 - Data type: json (single market object, same fields as GET /config/markets items)

- Error codes

 | HTTP Status | Code  | Message             |
 | :---------: | :---: | :-----------------: |
 | 404         | 30001 | Resource not found  |
 | 500         | 99999 | Internal server error |

---

## GET /config/regions

- Description: Get region list

- Request

 - Query params

 | Param     | Type   | Required | Description           | Example     |
 | :-------: | :----: | :------: | :-------------------: | :---------: |
 | market    | string | no       | Filter by market code  | "nordpool"  |
 | page      | int    | no       | Page number, from 1, default 1 | 1 |
 | page_size | int    | no       | Page size, default 100, max 500 | 100 |

- Response

 - Data type: json

 | Param       | Type   | Required | Description    | Example |
 | :---------: | :----: | :------: | :------------: | :-----: |
 | items       | array  | yes      | Data list      | -       |
 | total       | int    | yes      | Total count    | 100     |
 | page        | int    | yes      | Current page   | 1       |
 | page_size   | int    | yes      | Page size      | 100     |
 | total_pages | int    | yes      | Total pages    | 1       |

 items fields:

 | Param       | Type   | Required | Description      | Example     |
 | :---------: | :----: | :------: | :--------------: | :---------: |
 | id          | uint   | yes      | Primary key       | 1           |
 | market_code | string | yes      | Market code       | "nordpool"  |
 | code        | string | yes      | Region code       | "NO1"       |
 | name        | string | yes      | Display name      | "NO1"       |
 | enabled     | bool   | yes      | Enabled           | true        |
 | sort_order  | int    | no       | Sort order        | 0           |

- Error codes

 | HTTP Status | Code  | Message                |
 | :---------: | :---: | :--------------------: |
 | 500         | 99999 | Internal server error  |

---

## GET /config/regions/:id

- Description: Get region by ID

- Request

 - Path params

 | Param | Type | Required | Description  | Range  | Example |
 | :---: | :--: | :------: | :-----------: | :----: | :-----: |
 | id    | uint | yes      | Region ID     | (0,+∞) | 1       |

- Response

 - Data type: json (single region object, same fields as GET /config/regions items)

- Error codes

 | HTTP Status | Code  | Message             |
 | :---------: | :---: | :-----------------: |
 | 404         | 30001 | Resource not found  |
 | 500         | 99999 | Internal server error |
