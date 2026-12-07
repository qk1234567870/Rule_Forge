# Advertising（廣告）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：廣告。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [AdAwayAdvertisingTracking（直接訂閱）](AdAwayAdvertisingTracking/AdAwayAdvertisingTracking.json) | 1 |
| [addthis（直接訂閱）](addthis/addthis.json) | 1 |
| [adjust](adjust/README.md) | 2 |
| [Attributes（上游屬性子集）](Attributes/README.md) | 10 |
| [clearbit](clearbit/README.md) | 2 |
| [growingio（直接訂閱）](growingio/growingio.json) | 1 |
| [ogury](ogury/README.md) | 2 |
| [openx](openx/README.md) | 2 |
| [pubmatic（直接訂閱）](pubmatic/pubmatic.json) | 1 |
| [supersonic](supersonic/README.md) | 2 |
| [taboola（直接訂閱）](taboola/taboola.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Advertising（廣告） (domain-array) | 911 | [Advertising.json](Advertising.json) | 原始來源集合；範圍依來源 |
| category-ads (domain-array) | 851 | [category-ads.json](category-ads.json) | 原始來源集合；範圍依來源 |
| category-ads-all (domain-array) | 911 | [category-ads-all.json](category-ads-all.json) | 原始來源集合；範圍依來源 |
| category-ads-and-telemetry (domain-array) | 892 | [category-ads-and-telemetry.json](category-ads-and-telemetry.json) | 原始來源集合；範圍依來源 |
| category-ads-ir (domain-array) | 7 | [category-ads-ir.json](category-ads-ir.json) | 原始來源集合；範圍依來源 |
