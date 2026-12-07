# Cloudflare

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

官方名冊驅動：母公司全集為全部已歸屬下屬規則聯集；共享連線依賴不代表獨占所有權。

### 歸屬及產品說明

- Cloudflare：Cloudflare 網路及 DNS 服務。官方來源：https://www.cloudflare.com/products/
- Replicate：Replicate official API and documentation website; Cloudflare completed acquisition; no shared prediction delivery domains.。官方來源：https://blog.cloudflare.com/why-replicate-joining-cloudflare/

### 整體集合統計

原始集合：9；原始規則出現次數：221；去重候選：200；納入：200；排除：0。

| 規則類型 | 去重納入數 |
|---|---:|
| DOMAIN（精確網域） | 4 |
| DOMAIN-SUFFIX（網域後綴） | 74 |
| IP-CIDR（IPv4 網段） | 15 |
| IP-CIDR6（IPv6 網段） | 107 |

| 排除原因（唯一規則） | 數量 |
|---|---:|
| 無排除 | 0 |

以企業名稱命名的全集為已歸屬規則的遞迴去重聯集；平台不支援的類型另列 omissions。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| Cloudflare 全集 (ip-array) | 122 | [Cloudflare.ip.json](Cloudflare.ip.json) | 已審查衍生集合 |
| Cloudflare 全集 (domain-array) | 78 | [Cloudflare.json](Cloudflare.json) | 已審查衍生集合 |

| 分類 / 入口 | 集合數 |
|---|---:|
| [Replicate](Replicate/README.md) | 1 |
| [Sources（原始來源）](Sources/README.md) | 6 |

