# Apple（蘋果）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Apple：Apple 硬體、軟體及數位服務。官方來源：https://www.apple.com/newsroom/2026/01/2025-marked-a-record-breaking-year-for-apple-services/
- Applebot：Apple 搜尋爬蟲；來源 IP 非目的地服務網段。官方來源：https://support.apple.com/zh-tw/119829
- Beats：Beats 音訊產品。官方來源：https://www.apple.com/tw/welcome-beats/
- iCloud：iCloud 雲端同步、儲存及帳號服務。官方來源：https://www.apple.com/newsroom/2026/01/2025-marked-a-record-breaking-year-for-apple-services/

### 整體集合統計

原始集合：17；原始規則出現次數：3027；去重候選：1843；納入：1843；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 340 |
| DOMAIN-SUFFIX（網域後綴） | 1455 |
| IP-CIDR（IPv4 網段） | 25 |
| IP-CIDR6（IPv6 網段） | 3 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Apple 全集 (ip-array) | 28 | [Apple.ip.json](Apple.ip.json) | 已審查衍生集合 |
| Apple 全集 (domain-array) | 1815 | [Apple.json](Apple.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Applebot](Applebot/README.md) | 1 |
| [Beats](Beats/README.md) | 2 |
| [iCloud（蘋果雲端服務）](iCloud/README.md) | 2 |
| [iTunes（媒體管理服務）](iTunes/README.md) | 2 |
| [Sources（原始來源）](Sources/README.md) | 10 |

