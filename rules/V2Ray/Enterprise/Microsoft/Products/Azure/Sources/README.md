# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Azure：Microsoft Azure 雲端運算與服務標籤；網段可能包含第三方租戶。原始規則可能包含第三方依賴。

## 產品服務

| 分類 / 入口 | 集合數 |
|---|---:|
| [Products（產品與服務）](Products/README.md) | 15 |

## 網段、地區及技術子集

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [NetworkRanges（網段與網路範圍）](NetworkRanges/README.md) | 5 |
| [NetworkTags（網路服務標籤）](NetworkTags/README.md) | 3962 |

## 其他細項

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）](API/README.md) | 24 |
| [Functions（功能與依賴）](Functions/README.md) | 26 |

## 本頁細項訂閱

| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Azure-ARM-EnvironmentEndpoints (domain-array) | 24 | [Azure-ARM-EnvironmentEndpoints.json](Azure-ARM-EnvironmentEndpoints.json) | 原始來源集合；範圍依來源 |
| Azure-ARM-EnvironmentEndpoints-AzureChinaCloud (domain-array) | 8 | [Azure-ARM-EnvironmentEndpoints-AzureChinaCloud.json](Azure-ARM-EnvironmentEndpoints-AzureChinaCloud.json) | 原始來源集合；範圍依來源 |
| Azure-ARM-EnvironmentEndpoints-AzureCloud (domain-array) | 9 | [Azure-ARM-EnvironmentEndpoints-AzureCloud.json](Azure-ARM-EnvironmentEndpoints-AzureCloud.json) | 原始來源集合；範圍依來源 |
| Azure-ARM-EnvironmentEndpoints-AzureUSGovernment (domain-array) | 8 | [Azure-ARM-EnvironmentEndpoints-AzureUSGovernment.json](Azure-ARM-EnvironmentEndpoints-AzureUSGovernment.json) | 原始來源集合；範圍依來源 |
| 既有主集合（原始來源集合） (domain-array) | 180 | [Azure.json](Azure.json) | 原始來源集合；範圍依來源 |

