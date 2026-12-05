# GeoLocation（IP 地理定位）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：IP 地理定位。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [ipip](ipip/README.md) | 2 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ip-geo-detect (domain-array) | 1703 | [category-ip-geo-detect.json](category-ip-geo-detect.json) | 原始來源集合；範圍依來源 |
