# NTP（時間同步）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：時間同步。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [HongKongObservatoryNTP（直接訂閱）](HongKongObservatoryNTP/HongKongObservatoryNTP.json) | 1 |
| [JapanNICTNTP（直接訂閱）](JapanNICTNTP/JapanNICTNTP.json) | 1 |
| [TaiwanStandardTimeNTP（直接訂閱）](TaiwanStandardTimeNTP/TaiwanStandardTimeNTP.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ntp (domain-array) | 113 | [category-ntp.json](category-ntp.json) | 原始來源集合；範圍依來源 |
| category-ntp-cn（原始來源集合） (domain-array) | 23 | [category-ntp-cn.json](category-ntp-cn.json) | 原始來源集合；範圍依來源 |
| category-ntp-jp (domain-array) | 28 | [category-ntp-jp.json](category-ntp-jp.json) | 原始來源集合；範圍依來源 |
