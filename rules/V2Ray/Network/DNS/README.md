# DNS（網域解析）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：網域解析。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [AdGuardPublicDNS](AdGuardPublicDNS/README.md) | 1 |
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-httpdns-cn/category-httpdns-cn-ads.json) | 1 |
| [CleanBrowsingDNSAdult](CleanBrowsingDNSAdult/README.md) | 1 |
| [CleanBrowsingDNSFamily](CleanBrowsingDNSFamily/README.md) | 1 |
| [CleanBrowsingDNSSecurity](CleanBrowsingDNSSecurity/README.md) | 1 |
| [CleanBrowsingSharedDoH（直接訂閱）](CleanBrowsingSharedDoH/CleanBrowsingSharedDoH.json) | 1 |
| [cloudns（直接訂閱）](cloudns/cloudns.json) | 1 |
| [ControlDDNS1HostsLite](ControlDDNS1HostsLite/README.md) | 1 |
| [ControlDDNS1HostsPro](ControlDDNS1HostsPro/README.md) | 1 |
| [ControlDDNS1HostsXtra](ControlDDNS1HostsXtra/README.md) | 1 |
| [ControlDDNSAdGuard](ControlDDNSAdGuard/README.md) | 1 |
| [ControlDDNSAdsTracking](ControlDDNSAdsTracking/README.md) | 1 |
| [ControlDDNSFamily](ControlDDNSFamily/README.md) | 1 |
| [ControlDDNSHaGeZiLight](ControlDDNSHaGeZiLight/README.md) | 1 |
| [ControlDDNSHaGeZiNormal](ControlDDNSHaGeZiNormal/README.md) | 1 |
| [ControlDDNSHaGeZiPro](ControlDDNSHaGeZiPro/README.md) | 1 |
| [ControlDDNSHaGeZiProPlus](ControlDDNSHaGeZiProPlus/README.md) | 1 |
| [ControlDDNSHaGeZiTIF](ControlDDNSHaGeZiTIF/README.md) | 1 |
| [ControlDDNSHaGeZiUltimate](ControlDDNSHaGeZiUltimate/README.md) | 1 |
| [ControlDDNSMalware](ControlDDNSMalware/README.md) | 1 |
| [ControlDDNSOISDBasic](ControlDDNSOISDBasic/README.md) | 1 |
| [ControlDDNSOISDFull](ControlDDNSOISDFull/README.md) | 1 |
| [ControlDDNSSocial](ControlDDNSSocial/README.md) | 1 |
| [ControlDDNSStevenBlack](ControlDDNSStevenBlack/README.md) | 1 |
| [ControlDDNSUncensored](ControlDDNSUncensored/README.md) | 1 |
| [ControlDDNSUnfiltered](ControlDDNSUnfiltered/README.md) | 1 |
| [ControlDPublicDNS](ControlDPublicDNS/README.md) | 1 |
| [dynu（直接訂閱）](dynu/dynu.json) | 1 |
| [IANA](IANA/README.md) | 6 |
| [noip（直接訂閱）](noip/noip.json) | 1 |
| [Quad9](Quad9/README.md) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ddns (domain-array) | 111 | [category-ddns.json](category-ddns.json) | 原始來源集合；範圍依來源 |
| category-doh (domain-array) | 127 | [category-doh.json](category-doh.json) | 原始來源集合；範圍依來源 |
| category-httpdns-cn (domain-array) | 50 | [category-httpdns-cn.json](category-httpdns-cn.json) | 原始來源集合；範圍依來源 |
| ChinaDNSAcceleration (domain-array) | 109409 | [ChinaDNSAcceleration.json](ChinaDNSAcceleration.json) | 原始來源集合；範圍依來源 |
| DNSRootServers (ip-array) | 26 | [DNSRootServers.ip.json](DNSRootServers.ip.json) | 原始來源集合；範圍依來源 |
| DNSRootServers (domain-array) | 13 | [DNSRootServers.json](DNSRootServers.json) | 原始來源集合；範圍依來源 |
