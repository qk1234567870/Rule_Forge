# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

GitHub：GitHub 原始碼代管及開發協作。原始規則可能包含第三方依賴。

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）（直接訂閱）](API/GitHubRESTAPI.json) | 1 |
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/github/github--attr-telemetry.json) | 1 |
| [Functions（功能與依賴）](Functions/README.md) | 3 |
| [NetworkRanges（網段與網路範圍）](NetworkRanges/README.md) | 13 |
| [Products（產品與服務）](Products/README.md) | 3 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合 (domain-array) | 69 | [github.json](github.json) | 原始來源集合；範圍依來源 |
