# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

AWS：Amazon Web Services 雲端運算；共享租戶網路不納入預設總集合。原始規則可能包含第三方依賴。

## 產品服務

| 分類 / 入口 | 集合數 |
|---|---:|
| [Products（產品與服務）](Products/README.md) | 25 |

## 網段、地區及技術子集

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/AWS/aws--attr-cn.json) | 1 |
| [NetworkBorderGroup（網路邊界群組）](NetworkBorderGroup/README.md) | 126 |
| [NetworkRanges（網段與網路範圍）](NetworkRanges/README.md) | 2 |
| [Region（區域）](Region/README.md) | 43 |

## 其他細項

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）](API/README.md) | 107 |

## 本頁細項訂閱

| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| AWS-SDK-APIEndpoints (domain-array) | 9903 | [AWS-SDK-APIEndpoints.json](AWS-SDK-APIEndpoints.json) | 原始來源集合；範圍依來源 |
| 既有主集合（原始來源集合） (domain-array) | 396 | [AWS.json](AWS.json) | 原始來源集合；範圍依來源 |

