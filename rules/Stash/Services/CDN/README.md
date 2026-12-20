# CDN（內容傳遞）

[← 返回上一層](../README.md)

功能分類保留各上游原始集合及適用範圍。主集合不是此功能全部流量；地區、排除條件及技術子集請分別訂閱。

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

功能範圍：內容傳遞。原始來源集合、區域及例外條件各自保留，不代表全部服務流量。

| 分類 / 入口 | 集合數 |
|---|---:|
| [akamai（阿卡邁）](akamai/README.md) | 3 |
| [AkamaiControl（直接訂閱）](AkamaiControl/AkamaiControl.yaml) | 1 |
| [Attributes（上游屬性子集）](Attributes/README.md) | 4 |
| [baishancloud（直接訂閱）](baishancloud/baishancloud.yaml) | 1 |
| [bootcdn（直接訂閱）](bootcdn/bootcdn.yaml) | 1 |
| [cdn77（直接訂閱）](cdn77/cdn77.yaml) | 1 |
| [cloudflare-cn](cloudflare-cn/README.md) | 3 |
| [CloudflareJDCloudPartnerIP（直接訂閱）](CloudflareJDCloudPartnerIP/CloudflareJDCloudPartnerIP.yaml) | 1 |
| [cloudinary（直接訂閱）](cloudinary/cloudinary.yaml) | 1 |
| [dwion（直接訂閱）](dwion/dwion.yaml) | 1 |
| [imgix（直接訂閱）](imgix/imgix.yaml) | 1 |
| [jsdelivr（直接訂閱）](jsdelivr/jsdelivr.yaml) | 1 |
| [limelight（直接訂閱）](limelight/limelight.yaml) | 1 |
| [pagecdn（直接訂閱）](pagecdn/pagecdn.yaml) | 1 |
| [qiniu（直接訂閱）](qiniu/qiniu.yaml) | 1 |
| [quantil（直接訂閱）](quantil/quantil.yaml) | 1 |
| [stackpath（直接訂閱）](stackpath/stackpath.yaml) | 1 |
| [staticfile（直接訂閱）](staticfile/staticfile.yaml) | 1 |
| [upai（直接訂閱）](upai/upai.yaml) | 1 |
| [vrcdn（直接訂閱）](vrcdn/vrcdn.yaml) | 1 |
| [wangsu（直接訂閱）](wangsu/wangsu.yaml) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| category-cdn-!cn | 195 | [category-cdn-!cn.yaml](category-cdn-!cn.yaml) | 原始來源集合；範圍依來源 |
| category-cdn-cn | 99 | [category-cdn-cn.yaml](category-cdn-cn.yaml) | 原始來源集合；範圍依來源 |
