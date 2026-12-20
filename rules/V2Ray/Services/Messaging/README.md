# Messaging（即時通訊）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：即時通訊。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/category-communication/category-communication-ads.json) | 1 |
| [clubhouse（直接訂閱）](clubhouse/clubhouse.json) | 1 |
| [discord（即時通訊與社群）（直接訂閱）](discord/discord.json) | 1 |
| [DiscordPublishedEgressIP（直接訂閱）](DiscordPublishedEgressIP/DiscordPublishedEgressIP.ip.json) | 1 |
| [DiscordPublishedEgressIP-api（直接訂閱）](DiscordPublishedEgressIP-api/DiscordPublishedEgressIP-api.ip.json) | 1 |
| [DiscordPublishedEgressIP-media（直接訂閱）](DiscordPublishedEgressIP-media/DiscordPublishedEgressIP-media.ip.json) | 1 |
| [fluxer（直接訂閱）](fluxer/fluxer.json) | 1 |
| [freenode（直接訂閱）](freenode/freenode.json) | 1 |
| [KakaoAccount（直接訂閱）](KakaoAccount/KakaoAccount.json) | 1 |
| [KakaoAPI（直接訂閱）](KakaoAPI/KakaoAPI.json) | 1 |
| [KakaoAPIDestinationIP（直接訂閱）](KakaoAPIDestinationIP/KakaoAPIDestinationIP.ip.json) | 1 |
| [KakaoProfileLink（直接訂閱）](KakaoProfileLink/KakaoProfileLink.json) | 1 |
| [KakaoScrapEgress（直接訂閱）](KakaoScrapEgress/KakaoScrapEgress.ip.json) | 1 |
| [KakaoStatusAPI（直接訂閱）](KakaoStatusAPI/KakaoStatusAPI.json) | 1 |
| [KakaoWebhookEgress（直接訂閱）](KakaoWebhookEgress/KakaoWebhookEgress.ip.json) | 1 |
| [keybase（直接訂閱）](keybase/keybase.json) | 1 |
| [line（直接訂閱）](line/line.json) | 1 |
| [LINELogin（直接訂閱）](LINELogin/LINELogin.json) | 1 |
| [LINEMessagingAPI（直接訂閱）](LINEMessagingAPI/LINEMessagingAPI.json) | 1 |
| [LINEMessagingContentAPI（直接訂閱）](LINEMessagingContentAPI/LINEMessagingContentAPI.json) | 1 |
| [mailcom（直接訂閱）](mailcom/mailcom.json) | 1 |
| [matrix（直接訂閱）](matrix/matrix.json) | 1 |
| [nicegram](nicegram/README.md) | 2 |
| [signal（直接訂閱）](signal/signal.json) | 1 |
| [SipgateGermanyVoIP（直接訂閱）](SipgateGermanyVoIP/SipgateGermanyVoIP.json) | 1 |
| [talkatone（直接訂閱）](talkatone/talkatone.json) | 1 |
| [teamspeak（直接訂閱）](teamspeak/teamspeak.json) | 1 |
| [Telegram（即時通訊）](Telegram/README.md) | 1 |
| [TelegramBotAPI（直接訂閱）](TelegramBotAPI/TelegramBotAPI.json) | 1 |
| [temp-mail（直接訂閱）](temp-mail/temp-mail.json) | 1 |
| [twilio（原始來源集合）（直接訂閱）](twilio/twilio.json) | 1 |
| [WebexConnectivity（直接訂閱）](WebexConnectivity/WebexConnectivity.json) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-communication (domain-array) | 160 | [category-communication.json](category-communication.json) | 原始來源集合；範圍依來源 |
| category-voip (domain-array) | 9 | [category-voip.json](category-voip.json) | 原始來源集合；範圍依來源 |
