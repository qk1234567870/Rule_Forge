# Databricks

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明


### 整體集合統計

原始集合：7；原始規則出現次數：1921；去重候選：945；納入：945；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 0 |
| DOMAIN-SUFFIX（網域後綴） | 0 |
| IP-CIDR（IPv4 網段） | 945 |
| IP-CIDR6（IPv6 網段） | 0 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Databricks 全集 (ip-array) | 945 | [Databricks.ip.json](Databricks.ip.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [aws-inbound](aws-inbound/README.md) | 1 |
| [aws-outbound](aws-outbound/README.md) | 1 |
| [azure-inbound](azure-inbound/README.md) | 1 |
| [azure-outbound](azure-outbound/README.md) | 1 |
| [gcp-inbound](gcp-inbound/README.md) | 1 |
| [gcp-outbound](gcp-outbound/README.md) | 1 |
| [Sources（原始來源）（直接訂閱）](Sources/DatabricksCloudServiceIP.ip.json) | 1 |

