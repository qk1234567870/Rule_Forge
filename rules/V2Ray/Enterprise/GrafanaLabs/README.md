# GrafanaLabs

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- GrafanaCloud：Grafana Cloud 雲端監控與可觀測服務。官方來源：https://grafana.com/products/
- GrafanaLabs：Grafana Labs 自營雲端可觀測服務；不等同開源社群所有權。官方來源：https://grafana.com/products/

### 整體集合統計

原始集合：246；原始規則出現次數：1276；去重候選：619；納入：619；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 0 |
| DOMAIN-SUFFIX（網域後綴） | 2 |
| IP-CIDR（IPv4 網段） | 617 |
| IP-CIDR6（IPv6 網段） | 0 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| GrafanaLabs 全集 (ip-array) | 617 | [GrafanaLabs.ip.json](GrafanaLabs.ip.json) | 已審查衍生集合 |
| GrafanaLabs 全集 (domain-array) | 2 | [GrafanaLabs.json](GrafanaLabs.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [GrafanaCloud](GrafanaCloud/README.md) | 245 |
| [Sources（原始來源）（直接訂閱）](Sources/grafanalabs.json) | 1 |

