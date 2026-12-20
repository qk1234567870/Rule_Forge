# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Apple：Apple 硬體、軟體及數位服務。原始規則可能包含第三方依賴。

## 網段、地區及技術子集

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [NetworkRanges（網段與網路範圍）（直接訂閱）](NetworkRanges/AppleNetworkInfrastructure.ip.json) | 1 |

## 其他細項

| 分類 / 入口 | 集合數 |
|---|---:|
| [APNs（推播通知 APNs）（直接訂閱）](APNs/AppleAPNsBroadcast.json) | 1 |
| [AppleIntelligence（直接訂閱）](AppleIntelligence/apple-intelligence.json) | 1 |
| [Developer](Developer/README.md) | 2 |
| [Enterprise（企業服務依賴）（直接訂閱）](Enterprise/AppleEnterpriseDependencies.json) | 1 |
| [NTP（時間同步 NTP）（直接訂閱）](NTP/AppleNTP.json) | 1 |

## 本頁細項訂閱

| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合（原始來源集合） (domain-array) | 1786 | [Apple.json](Apple.json) | 原始來源集合；範圍依來源 |

