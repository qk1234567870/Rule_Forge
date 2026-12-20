# NTP（時間同步）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：時間同步。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [HongKongObservatoryNTP（直接訂閱）](HongKongObservatoryNTP/HongKongObservatoryNTP.list) | 1 |
| [JapanNICTNTP（直接訂閱）](JapanNICTNTP/JapanNICTNTP.list) | 1 |
| [TaiwanStandardTimeNTP（直接訂閱）](TaiwanStandardTimeNTP/TaiwanStandardTimeNTP.list) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ntp | 113 | [category-ntp.list](category-ntp.list) | 原始來源集合；範圍依來源 |
| category-ntp-cn（原始來源集合） | 23 | [category-ntp-cn.list](category-ntp-cn.list) | 原始來源集合；範圍依來源 |
| category-ntp-jp | 28 | [category-ntp-jp.list](category-ntp-jp.list) | 原始來源集合；範圍依來源 |
