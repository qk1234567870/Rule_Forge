# Proxy（代理）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：代理。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [ceno（直接訂閱）](ceno/ceno.json) | 1 |
| [citizenlab（直接訂閱）](citizenlab/citizenlab.json) | 1 |
| [epicbrowser（直接訂閱）](epicbrowser/epicbrowser.json) | 1 |
| [greatfire（直接訂閱）](greatfire/greatfire.json) | 1 |
| [haveibeenpwned（直接訂閱）](haveibeenpwned/haveibeenpwned.json) | 1 |
| [lantern（直接訂閱）](lantern/lantern.json) | 1 |
| [ngrok（直接訂閱）](ngrok/ngrok.json) | 1 |
| [paskoocheh（直接訂閱）](paskoocheh/paskoocheh.json) | 1 |
| [pinggy（直接訂閱）](pinggy/pinggy.json) | 1 |
| [remnawave（直接訂閱）](remnawave/remnawave.json) | 1 |
| [softether（直接訂閱）](softether/softether.json) | 1 |
| [Tor](Tor/README.md) | 7 |
| [torproject（直接訂閱）](torproject/torproject.json) | 1 |
| [v2ray（直接訂閱）](v2ray/v2ray.json) | 1 |
| [vpngate（直接訂閱）](vpngate/vpngate.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-anticensorship (domain-array) | 128 | [category-anticensorship.json](category-anticensorship.json) | 原始來源集合；範圍依來源 |
| category-proxy-tunnels (domain-array) | 16 | [category-proxy-tunnels.json](category-proxy-tunnels.json) | 原始來源集合；範圍依來源 |
