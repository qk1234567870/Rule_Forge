# Storage（雲端儲存）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：雲端儲存。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [115（直接訂閱）](115/115.json) | 1 |
| [Attributes（上游屬性子集）](Attributes/README.md) | 2 |
| [cowtransfer（直接訂閱）](cowtransfer/cowtransfer.json) | 1 |
| [lanzou（直接訂閱）](lanzou/lanzou.json) | 1 |
| [mega（直接訂閱）](mega/mega.json) | 1 |
| [pikpak](pikpak/README.md) | 3 |
| [terabox（直接訂閱）](terabox/terabox.json) | 1 |
| [usersdrive（直接訂閱）](usersdrive/usersdrive.json) | 1 |
| [wenshushu（直接訂閱）](wenshushu/wenshushu.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-netdisk-!cn (domain-array) | 59 | [category-netdisk-!cn.json](category-netdisk-!cn.json) | 原始來源集合；範圍依來源 |
| category-netdisk-cn (domain-array) | 91 | [category-netdisk-cn.json](category-netdisk-cn.json) | 原始來源集合；範圍依來源 |
