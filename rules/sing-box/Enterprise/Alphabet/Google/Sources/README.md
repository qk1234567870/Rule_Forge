# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Google：Google 自營產品與服務。原始規則可能包含第三方依賴。

| 分類 / 入口 | 集合數 |
|---|---:|
| [AgentPlatform（AI Agent 平台）](AgentPlatform/README.md) | 4 |
| [Attributes（上游屬性子集）](Attributes/README.md) | 4 |
| [Authentication（認證）（直接訂閱）](Authentication/GoogleIdentity.json) | 1 |
| [DNS（公共 DNS）（直接訂閱）](DNS/GooglePublicDNS.json) | 1 |
| [FCM（Firebase 推播 FCM）](FCM/README.md) | 2 |
| [NetworkRanges（網段與網路範圍）](NetworkRanges/README.md) | 6 |
| [NTP（時間同步 NTP）（直接訂閱）](NTP/GoogleNTP.json) | 1 |
| [PublicCA（公開憑證服務）](PublicCA/README.md) | 3 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合 | 1159 | [Google.json](Google.json) | 原始來源集合；範圍依來源 |
