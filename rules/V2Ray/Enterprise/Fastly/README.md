# Fastly

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Fastly：Fastly CDN 服務及其公開出口網段；不代表客戶目的地專屬 IP。。官方來源：https://investors.fastly.com/sec-filings/sec-filing/10-k/0001517413-26-000053

### 整體集合統計

原始集合：2；原始規則出現次數：33；去重候選：33；納入：33；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 0 |
| DOMAIN-SUFFIX（網域後綴） | 9 |
| IP-CIDR（IPv4 網段） | 21 |
| IP-CIDR6（IPv6 網段） | 3 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Fastly 全集 (ip-array) | 24 | [Fastly.ip.json](Fastly.ip.json) | 已審查衍生集合 |
| Fastly 全集 (domain-array) | 9 | [Fastly.json](Fastly.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Sources（原始來源）](Sources/README.md) | 2 |

