# Atlassian

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Atlassian：Atlassian 協作及開發服務。官方來源：https://www.atlassian.com/software
- Bitbucket：Bitbucket 原始碼代管。官方來源：https://www.atlassian.com/software
- Trello：Trello 專案管理。官方來源：https://www.atlassian.com/software

### 整體集合統計

原始集合：6；原始規則出現次數：202；去重候選：200；納入：200；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 10 |
| DOMAIN-SUFFIX（網域後綴） | 11 |
| IP-CIDR（IPv4 網段） | 115 |
| IP-CIDR6（IPv6 網段） | 60 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Atlassian 全集 (ip-array) | 175 | [Atlassian.ip.json](Atlassian.ip.json) | 已審查衍生集合 |
| Atlassian 全集 (domain-array) | 25 | [Atlassian.json](Atlassian.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Bitbucket](Bitbucket/README.md) | 1 |
| [Sources（原始來源）](Sources/README.md) | 2 |
| [Trello](Trello/README.md) | 3 |

