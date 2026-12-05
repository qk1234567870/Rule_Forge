# DNS（網域解析）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：網域解析。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [AdGuardPublicDNS（直接訂閱）](AdGuardPublicDNS/AdGuardPublicDNS.json) | 1 |
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-httpdns-cn/category-httpdns-cn-ads.json) | 1 |
| [CleanBrowsingDNSAdult（直接訂閱）](CleanBrowsingDNSAdult/CleanBrowsingDNSAdult.json) | 1 |
| [CleanBrowsingDNSFamily（直接訂閱）](CleanBrowsingDNSFamily/CleanBrowsingDNSFamily.json) | 1 |
| [CleanBrowsingDNSSecurity（直接訂閱）](CleanBrowsingDNSSecurity/CleanBrowsingDNSSecurity.json) | 1 |
| [CleanBrowsingSharedDoH（直接訂閱）](CleanBrowsingSharedDoH/CleanBrowsingSharedDoH.json) | 1 |
| [cloudns（直接訂閱）](cloudns/cloudns.json) | 1 |
| [ControlDDNS1HostsLite（直接訂閱）](ControlDDNS1HostsLite/ControlDDNS1HostsLite.json) | 1 |
| [ControlDDNS1HostsPro（直接訂閱）](ControlDDNS1HostsPro/ControlDDNS1HostsPro.json) | 1 |
| [ControlDDNS1HostsXtra（直接訂閱）](ControlDDNS1HostsXtra/ControlDDNS1HostsXtra.json) | 1 |
| [ControlDDNSAdGuard（直接訂閱）](ControlDDNSAdGuard/ControlDDNSAdGuard.json) | 1 |
| [ControlDDNSAdsTracking（直接訂閱）](ControlDDNSAdsTracking/ControlDDNSAdsTracking.json) | 1 |
| [ControlDDNSFamily（直接訂閱）](ControlDDNSFamily/ControlDDNSFamily.json) | 1 |
| [ControlDDNSHaGeZiLight（直接訂閱）](ControlDDNSHaGeZiLight/ControlDDNSHaGeZiLight.json) | 1 |
| [ControlDDNSHaGeZiNormal（直接訂閱）](ControlDDNSHaGeZiNormal/ControlDDNSHaGeZiNormal.json) | 1 |
| [ControlDDNSHaGeZiPro（直接訂閱）](ControlDDNSHaGeZiPro/ControlDDNSHaGeZiPro.json) | 1 |
| [ControlDDNSHaGeZiProPlus（直接訂閱）](ControlDDNSHaGeZiProPlus/ControlDDNSHaGeZiProPlus.json) | 1 |
| [ControlDDNSHaGeZiTIF（直接訂閱）](ControlDDNSHaGeZiTIF/ControlDDNSHaGeZiTIF.json) | 1 |
| [ControlDDNSHaGeZiUltimate（直接訂閱）](ControlDDNSHaGeZiUltimate/ControlDDNSHaGeZiUltimate.json) | 1 |
| [ControlDDNSMalware（直接訂閱）](ControlDDNSMalware/ControlDDNSMalware.json) | 1 |
| [ControlDDNSOISDBasic（直接訂閱）](ControlDDNSOISDBasic/ControlDDNSOISDBasic.json) | 1 |
| [ControlDDNSOISDFull（直接訂閱）](ControlDDNSOISDFull/ControlDDNSOISDFull.json) | 1 |
| [ControlDDNSSocial（直接訂閱）](ControlDDNSSocial/ControlDDNSSocial.json) | 1 |
| [ControlDDNSStevenBlack（直接訂閱）](ControlDDNSStevenBlack/ControlDDNSStevenBlack.json) | 1 |
| [ControlDDNSUncensored（直接訂閱）](ControlDDNSUncensored/ControlDDNSUncensored.json) | 1 |
| [ControlDDNSUnfiltered（直接訂閱）](ControlDDNSUnfiltered/ControlDDNSUnfiltered.json) | 1 |
| [ControlDPublicDNS（直接訂閱）](ControlDPublicDNS/ControlDPublicDNS.json) | 1 |
| [dynu（直接訂閱）](dynu/dynu.json) | 1 |
| [IANA](IANA/README.md) | 6 |
| [noip（直接訂閱）](noip/noip.json) | 1 |
| [Quad9（直接訂閱）](Quad9/Products/Quad9PublicDNS.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-ddns | 111 | [category-ddns.json](category-ddns.json) | 原始來源集合；範圍依來源 |
| category-doh | 127 | [category-doh.json](category-doh.json) | 原始來源集合；範圍依來源 |
| category-httpdns-cn | 50 | [category-httpdns-cn.json](category-httpdns-cn.json) | 原始來源集合；範圍依來源 |
| ChinaDNSAcceleration | 109409 | [ChinaDNSAcceleration.json](ChinaDNSAcceleration.json) | 原始來源集合；範圍依來源 |
| DNSRootServers | 39 | [DNSRootServers.json](DNSRootServers.json) | 原始來源集合；範圍依來源 |
