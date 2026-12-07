# DNS（網域解析）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：網域解析。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-httpdns-cn/category-httpdns-cn-ads.yaml) | 1 |
| [cloudns（直接訂閱）](cloudns/cloudns.yaml) | 1 |
| [dynu（直接訂閱）](dynu/dynu.yaml) | 1 |
| [IANA](IANA/README.md) | 6 |
| [noip（直接訂閱）](noip/noip.yaml) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ddns | 111 | [category-ddns.yaml](category-ddns.yaml) | 原始來源集合；範圍依來源 |
| category-doh | 72 | [category-doh.yaml](category-doh.yaml) | 原始來源集合；範圍依來源 |
| category-httpdns-cn | 50 | [category-httpdns-cn.yaml](category-httpdns-cn.yaml) | 原始來源集合；範圍依來源 |
| ChinaDNSAcceleration | 108713 | [ChinaDNSAcceleration.yaml](ChinaDNSAcceleration.yaml) | 原始來源集合；範圍依來源 |
| DNSRootServers | 39 | [DNSRootServers.yaml](DNSRootServers.yaml) | 原始來源集合；範圍依來源 |
