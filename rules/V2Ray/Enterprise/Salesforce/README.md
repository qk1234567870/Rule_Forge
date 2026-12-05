# Salesforce（賽富時）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Salesforce：Salesforce 已完成收購 Slack。官方來源：https://www.salesforce.com/news/press-releases/2021/07/21/salesforce-slack-deal-close/
- Slack：Slack 團隊通訊。官方來源：https://www.salesforce.com/news/press-releases/2021/07/21/salesforce-slack-deal-close/

### 整體集合統計

原始集合：5；原始規則出現次數：120；去重候選：120；納入：120；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 1 |
| DOMAIN-SUFFIX（網域後綴） | 67 |
| IP-CIDR（IPv4 網段） | 51 |
| IP-CIDR6（IPv6 網段） | 0 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Salesforce 全集 (ip-array) | 51 | [Salesforce.ip.json](Salesforce.ip.json) | 已審查衍生集合 |
| Salesforce 全集 (domain-array) | 69 | [Salesforce.json](Salesforce.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Heroku](Heroku/README.md) | 1 |
| [Quip](Quip/README.md) | 1 |
| [Slack](Slack/README.md) | 1 |
| [Sources（原始來源）](Sources/README.md) | 2 |

