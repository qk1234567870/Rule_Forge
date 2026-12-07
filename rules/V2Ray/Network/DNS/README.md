# DNS（網域解析）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：網域解析。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-httpdns-cn/category-httpdns-cn-ads.json) | 1 |
| [cloudns（直接訂閱）](cloudns/cloudns.json) | 1 |
| [dynu（直接訂閱）](dynu/dynu.json) | 1 |
| [IANA](IANA/README.md) | 6 |
| [noip（直接訂閱）](noip/noip.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ddns (domain-array) | 111 | [category-ddns.json](category-ddns.json) | 原始來源集合；範圍依來源 |
| category-doh (domain-array) | 72 | [category-doh.json](category-doh.json) | 原始來源集合；範圍依來源 |
| category-httpdns-cn (domain-array) | 50 | [category-httpdns-cn.json](category-httpdns-cn.json) | 原始來源集合；範圍依來源 |
| ChinaDNSAcceleration (domain-array) | 108713 | [ChinaDNSAcceleration.json](ChinaDNSAcceleration.json) | 原始來源集合；範圍依來源 |
| DNSRootServers (ip-array) | 26 | [DNSRootServers.ip.json](DNSRootServers.ip.json) | 原始來源集合；範圍依來源 |
| DNSRootServers (domain-array) | 13 | [DNSRootServers.json](DNSRootServers.json) | 原始來源集合；範圍依來源 |
