---
name: omnivision-mosfet-query
description: Use when querying MOSFET product data (VTH, RDSON, package, datasheet) from omnivision-group.com for WILLSEMI/OMNIVISION semiconductor products
---

# OmniVision MOSFET 数据查询

## 概述

通过 OmniVision 官网 API 批量查询 MOSFET 产品的电气参数（VTH、RDSON 等），无需浏览器渲染。

## API 端点

| 功能 | 方法 | URL |
|------|------|-----|
| 搜索产品 | GET | `/server/data/open/product/page?keywords={PN}&pageSize=10&pageNo=1` |

**必需请求头：**
```
X-TENANT-ID: release:ov202410
User-Agent: Mozilla/5.0 (任意合理值)
```

缺少 tenant header 会返回 `{"code":"TENANT_ERROR","message":"Tenant ID not defined!"}` 且 HTTP 400。

## 快速查询模板

```bash
curl -s -H 'X-TENANT-ID: release:ov202410' -H 'User-Agent: Mozilla/5.0' \
  'https://www.omnivision-group.com/server/data/open/product/page?keywords={PN}&pageSize=10&pageNo=1'
```

## 返回结构

```json
{
  "success": true,
  "data": {
    "data": [
      {
        "partNo": "WNM03330DN",
        "id": "657a75e835997b6519e19a61",
        "propertyValue": [
          {"key": "VGS(th)(V)(Typ.)", "value": "1.7"},
          {"key": "RDS(ON)@VGS=10V(mΩ)(Typ.)", "value": "2.7"},
          {"key": "RDS(ON)@VGS=10V(mΩ)(Max.)", "value": "3.4"}
        ],
        "files": [...]
      }
    ]
  }
}
```

**注意：** 数据在 `data.data`（产品数组），**不是** `data.records`。

## 可查询的参数

API 返回 `propertyValue` 数组，常见 key 包括：

| 参数 | propertyValue key |
|------|-------------------|
| 阈值电压 VTH | `VGS(th)(V)(Typ.)` |
| 导通电阻 RDSON | `RDS(ON)@VGS=10V(mΩ)(Typ.)` / `(Max.)` |
| 封装 | `Package` |
| 漏源电压 VDS | `VDS(V) (Max.)` |
| 栅源电压 VGS | `VGS(V) (Max.)` |
| 状态 | `Status` (MP=量产) |

**注意：** RDSON 有多个键（@VGS=10V/4.5V/2.5V × Typ./Max.），查询时需确认用户需要哪个值。

## Python 批量查询示例

```python
import json, time
from hermes_tools import terminal

def query_ov(part_numbers):
    """查询 OmniVision 产品参数，返回原始 propertyValue 数组"""
    results = {}
    for pn in part_numbers:
        url = f'https://www.omnivision-group.com/server/data/open/product/page?keywords={pn}&pageSize=10&pageNo=1'
        cmd = f"curl -s -H 'X-TENANT-ID: release:ov202410' -H 'User-Agent: Mozilla/5.0' '{url}'"
        r = terminal(cmd, timeout=30)
        data = json.loads(r['output'])
        items = data.get('data', {}).get('data', [])
        
        for item in items:
            if item.get('partNo', '').upper() == pn.upper():
                results[pn] = item.get('propertyValue', [])
                break
        time.sleep(0.3)  # 避免风控
    return results
```

## 已知陷阱

- **搜索非精确匹配：** `keywords=WNM04305DN` 可能返回 `WNMD04305DN`，需逐条比对 `partNo` 字段
- **多个 RDSON 键：** 不指定 `@VGS=10V` + `(Max.)` 会取到错误值或 N/A
- **部分型号未上架：** 约 30/45 的型号在官网搜索无结果，可能是未发布或型号变体
- **批量查询间隔：** 建议 0.3s 间隔，避免触发风控
- **SPA 页面：** curl 直接抓 HTML 只能得到空壳，必须用 API
- **N/A 值：** 部分产品的某些参数返回字符串 "N/A"，需过滤