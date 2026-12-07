# AD Core — 廣告攔截

以已准入來源產製，不另行下載。八平台使用同一資料集及原生渲染器。

- [V2Fly DLC](https://github.com/v2fly/domain-list-community)（MIT）
- [AdAway 原始 hosts](https://github.com/AdAway/adaway.github.io/blob/master/hosts.txt)（CC BY 3.0；僅廣告＋追蹤名單）

AdAway 狀態：ok

| 平台 | Advertising | Advertising_Tracking | China_Advertising | China_Advertising_Tracking |
| --- | --- | --- | --- | --- |
| Shadowrocket | [Advertising（308）](Shadowrocket/Advertising.list) | [Advertising_Tracking（1307）](Shadowrocket/Advertising_Tracking.list) | [China_Advertising（489）](Shadowrocket/China_Advertising.list) | [China_Advertising_Tracking（876）](Shadowrocket/China_Advertising_Tracking.list) |
| Surge | [Advertising（308）](Surge/Advertising.list) | [Advertising_Tracking（1307）](Surge/Advertising_Tracking.list) | [China_Advertising（489）](Surge/China_Advertising.list) | [China_Advertising_Tracking（876）](Surge/China_Advertising_Tracking.list) |
| Loon | [Advertising（308）](Loon/Advertising.list) | [Advertising_Tracking（1307）](Loon/Advertising_Tracking.list) | [China_Advertising（489）](Loon/China_Advertising.list) | [China_Advertising_Tracking（876）](Loon/China_Advertising_Tracking.list) |
| QuantumultX | [Advertising（308）](QuantumultX/Advertising.list) | [Advertising_Tracking（1307）](QuantumultX/Advertising_Tracking.list) | [China_Advertising（489）](QuantumultX/China_Advertising.list) | [China_Advertising_Tracking（876）](QuantumultX/China_Advertising_Tracking.list) |
| Mihomo | [Advertising（308）](Mihomo/Advertising.yaml) | [Advertising_Tracking（1307）](Mihomo/Advertising_Tracking.yaml) | [China_Advertising（489）](Mihomo/China_Advertising.yaml) | [China_Advertising_Tracking（876）](Mihomo/China_Advertising_Tracking.yaml) |
| Stash | [Advertising（308）](Stash/Advertising.yaml) | [Advertising_Tracking（1307）](Stash/Advertising_Tracking.yaml) | [China_Advertising（489）](Stash/China_Advertising.yaml) | [China_Advertising_Tracking（876）](Stash/China_Advertising_Tracking.yaml) |
| sing-box | [Advertising（308）](sing-box/Advertising.json) | [Advertising_Tracking（1307）](sing-box/Advertising_Tracking.json) | [China_Advertising（489）](sing-box/China_Advertising.json) | [China_Advertising_Tracking（876）](sing-box/China_Advertising_Tracking.json) |
| V2Ray | [Advertising（308）](V2Ray/Advertising.json) | [Advertising_Tracking（1307）](V2Ray/Advertising_Tracking.json) | [China_Advertising（489）](V2Ray/China_Advertising.json) | [China_Advertising_Tracking（876）](V2Ray/China_Advertising_Tracking.json) |

Advertising 為來源標記的廣告域名（不保證上游沒有追蹤項目）；Advertising_Tracking 另含 AdAway。
不匯入任意 URL、路徑、正則、關鍵字、IP、ASN 或未核實來源。DNS 目的地優先排除。
Quantumult X 使用 reject；其餘平台由使用者指定拒絕策略。Mihomo／Stash 使用 classical YAML，sing-box 使用 source rule-set JSON，V2Ray 使用 routing domain array（非完整設定檔）。
本版取消 AD/LIST、AD/JSON 通用輸出；原有一般平台訂閱路徑仍保留。

## 全球與中國大陸互斥分類
Advertising、Advertising_Tracking 僅收錄具非中國大陸市場證據的廣告／追蹤；China_Advertising、China_Advertising_Tracking 僅收錄具中國市場或中國網域命名空間證據的項目。
同一區域判定套用兩種廣告分類。全球與中國規則不存在精確或後綴匹配重疊；無法拆分的跨區域廣泛後綴暫不發布，保留於區域稽核報告。
全球依 V2Fly geolocation-!cn 或人工核實 International_Advertising／International_Advertising_Tracking；中國依 cn／geolocation-cn／tld-cn 或人工核實 China_Advertising／China_Advertising_Tracking。未辨識或衝突項目只留稽核，不發布至兩區。區域狀態：ok；暫扣候選：5322。
