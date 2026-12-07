# Datadog

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Datadog：Datadog 可觀測性、安全及 API；監測探針與共享網段不代表專屬目的地。。官方來源：https://investors.datadoghq.com/sec-filings/sec-filing/10-k/0001628280-26-008819

### 整體集合統計

原始集合：109；原始規則出現次數：1355；去重候選：383；納入：383；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 14 |
| DOMAIN-SUFFIX（網域後綴） | 0 |
| IP-CIDR（IPv4 網段） | 276 |
| IP-CIDR6（IPv6 網段） | 93 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Datadog 全集 (ip-array) | 369 | [Datadog.ip.json](Datadog.ip.json) | 已審查衍生集合 |
| Datadog 全集 (domain-array) | 14 | [Datadog.json](Datadog.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Sources（原始來源）](Sources/README.md) | 109 |

