# Oracle（甲骨文）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Oracle：Oracle 企業軟體及 OCI 雲端服務。官方來源：https://www.oracle.com/products/
- OracleCloud：Oracle Cloud Infrastructure（OCI）雲端運算、區域與服務端點；公有網段包含客戶租戶。官方來源：https://www.oracle.com/products/

### 整體集合統計

原始集合：63；原始規則出現次數：3454；去重候選：1142；納入：1142；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 2 |
| DOMAIN-SUFFIX（網域後綴） | 19 |
| IP-CIDR（IPv4 網段） | 1121 |
| IP-CIDR6（IPv6 網段） | 0 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Oracle 全集 (ip-array) | 1121 | [Oracle.ip.json](Oracle.ip.json) | 已審查衍生集合 |
| Oracle 全集 (domain-array) | 21 | [Oracle.json](Oracle.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [OracleCloud（甲骨文雲端）](OracleCloud/README.md) | 61 |
| [Sources（原始來源）](Sources/README.md) | 2 |

