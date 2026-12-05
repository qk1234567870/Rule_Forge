# Authentication（身分驗證）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：身分驗證。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [agilebits（直接訂閱）](agilebits/agilebits.yaml) | 1 |
| [bitwarden（直接訂閱）](bitwarden/bitwarden.yaml) | 1 |
| [lastpass（直接訂閱）](lastpass/lastpass.yaml) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-number-verification-cn | 7 | [category-number-verification-cn.yaml](category-number-verification-cn.yaml) | 原始來源集合；範圍依來源 |
| category-password-management | 32 | [category-password-management.yaml](category-password-management.yaml) | 原始來源集合；範圍依來源 |
