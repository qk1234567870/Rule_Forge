# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Cloudflare：Cloudflare 網路及 DNS 服務。原始規則可能包含第三方依賴。

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）（直接訂閱）](API/CloudflareAPI.json) | 1 |
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [NetworkRanges（網段與網路範圍）（直接訂閱）](NetworkRanges/CloudflareInfrastructure.ip.json) | 1 |
| [Products（產品與服務）（直接訂閱）](Products/CloudflareNTP.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合 (domain-array) | 74 | [cloudflare.json](cloudflare.json) | 原始來源集合；範圍依來源 |
