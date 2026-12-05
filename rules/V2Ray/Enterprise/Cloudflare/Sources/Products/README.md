# Products（產品與服務）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Cloudflare：Cloudflare 網路及 DNS 服務。原始規則可能包含第三方依賴。


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| NTP（時間同步 NTP） (domain-array) | 1 | [CloudflareNTP.json](CloudflareNTP.json) | 原始來源集合；範圍依來源 |
| PublicDNS (ip-array) | 4 | [CloudflarePublicDNS.ip.json](CloudflarePublicDNS.ip.json) | 原始來源集合；範圍依來源 |
| PublicDNS (domain-array) | 2 | [CloudflarePublicDNS.json](CloudflarePublicDNS.json) | 原始來源集合；範圍依來源 |
