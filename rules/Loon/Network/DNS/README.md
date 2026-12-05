# DNS（網域解析）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：網域解析。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [AdGuardPublicDNS（直接訂閱）](AdGuardPublicDNS/AdGuardPublicDNS.list) | 1 |
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-httpdns-cn/category-httpdns-cn-ads.list) | 1 |
| [CleanBrowsingDNSAdult（直接訂閱）](CleanBrowsingDNSAdult/CleanBrowsingDNSAdult.list) | 1 |
| [CleanBrowsingDNSFamily（直接訂閱）](CleanBrowsingDNSFamily/CleanBrowsingDNSFamily.list) | 1 |
| [CleanBrowsingDNSSecurity（直接訂閱）](CleanBrowsingDNSSecurity/CleanBrowsingDNSSecurity.list) | 1 |
| [CleanBrowsingSharedDoH（直接訂閱）](CleanBrowsingSharedDoH/CleanBrowsingSharedDoH.list) | 1 |
| [cloudns（直接訂閱）](cloudns/cloudns.list) | 1 |
| [ControlDDNS1HostsLite（直接訂閱）](ControlDDNS1HostsLite/ControlDDNS1HostsLite.list) | 1 |
| [ControlDDNS1HostsPro（直接訂閱）](ControlDDNS1HostsPro/ControlDDNS1HostsPro.list) | 1 |
| [ControlDDNS1HostsXtra（直接訂閱）](ControlDDNS1HostsXtra/ControlDDNS1HostsXtra.list) | 1 |
| [ControlDDNSAdGuard（直接訂閱）](ControlDDNSAdGuard/ControlDDNSAdGuard.list) | 1 |
| [ControlDDNSAdsTracking（直接訂閱）](ControlDDNSAdsTracking/ControlDDNSAdsTracking.list) | 1 |
| [ControlDDNSFamily（直接訂閱）](ControlDDNSFamily/ControlDDNSFamily.list) | 1 |
| [ControlDDNSHaGeZiLight（直接訂閱）](ControlDDNSHaGeZiLight/ControlDDNSHaGeZiLight.list) | 1 |
| [ControlDDNSHaGeZiNormal（直接訂閱）](ControlDDNSHaGeZiNormal/ControlDDNSHaGeZiNormal.list) | 1 |
| [ControlDDNSHaGeZiPro（直接訂閱）](ControlDDNSHaGeZiPro/ControlDDNSHaGeZiPro.list) | 1 |
| [ControlDDNSHaGeZiProPlus（直接訂閱）](ControlDDNSHaGeZiProPlus/ControlDDNSHaGeZiProPlus.list) | 1 |
| [ControlDDNSHaGeZiTIF（直接訂閱）](ControlDDNSHaGeZiTIF/ControlDDNSHaGeZiTIF.list) | 1 |
| [ControlDDNSHaGeZiUltimate（直接訂閱）](ControlDDNSHaGeZiUltimate/ControlDDNSHaGeZiUltimate.list) | 1 |
| [ControlDDNSMalware（直接訂閱）](ControlDDNSMalware/ControlDDNSMalware.list) | 1 |
| [ControlDDNSOISDBasic（直接訂閱）](ControlDDNSOISDBasic/ControlDDNSOISDBasic.list) | 1 |
| [ControlDDNSOISDFull（直接訂閱）](ControlDDNSOISDFull/ControlDDNSOISDFull.list) | 1 |
| [ControlDDNSSocial（直接訂閱）](ControlDDNSSocial/ControlDDNSSocial.list) | 1 |
| [ControlDDNSStevenBlack（直接訂閱）](ControlDDNSStevenBlack/ControlDDNSStevenBlack.list) | 1 |
| [ControlDDNSUncensored（直接訂閱）](ControlDDNSUncensored/ControlDDNSUncensored.list) | 1 |
| [ControlDDNSUnfiltered（直接訂閱）](ControlDDNSUnfiltered/ControlDDNSUnfiltered.list) | 1 |
| [ControlDPublicDNS（直接訂閱）](ControlDPublicDNS/ControlDPublicDNS.list) | 1 |
| [dynu（直接訂閱）](dynu/dynu.list) | 1 |
| [IANA](IANA/README.md) | 6 |
| [noip（直接訂閱）](noip/noip.list) | 1 |
| [Quad9（直接訂閱）](Quad9/Products/Quad9PublicDNS.list) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ddns | 111 | [category-ddns.list](category-ddns.list) | 原始來源集合；範圍依來源 |
| category-doh | 127 | [category-doh.list](category-doh.list) | 原始來源集合；範圍依來源 |
| category-httpdns-cn | 50 | [category-httpdns-cn.list](category-httpdns-cn.list) | 原始來源集合；範圍依來源 |
| ChinaDNSAcceleration | 109409 | [ChinaDNSAcceleration.list](ChinaDNSAcceleration.list) | 原始來源集合；範圍依來源 |
| DNSRootServers | 39 | [DNSRootServers.list](DNSRootServers.list) | 原始來源集合；範圍依來源 |
