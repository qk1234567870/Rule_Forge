# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

DigitalOcean：DigitalOcean 雲端控制面及基礎設施。。原始規則可能包含第三方依賴。

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）（直接訂閱）](API/DigitalOceanControlAPI.json) | 1 |
| [NetworkRanges（網段與網路範圍）（直接訂閱）](NetworkRanges/DigitalOceanInfrastructure.ip.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合 (domain-array) | 20 | [DigitalOcean.json](DigitalOcean.json) | 原始來源集合；範圍依來源 |
