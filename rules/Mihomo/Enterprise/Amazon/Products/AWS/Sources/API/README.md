# API（API 端點）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

AWS：Amazon Web Services 雲端運算；共享租戶網路不納入預設總集合。原始規則可能包含第三方依賴。

## 其他細項

| 分類 / 入口 | 集合數 |
|---|---:|
| [Location](Location/README.md) | 23 |
| [S3](S3/README.md) | 41 |
| [STS](STS/README.md) | 41 |

## 本頁細項訂閱

| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| CloudWatchAPI | 8 | [AWSCloudWatchAPI.yaml](AWSCloudWatchAPI.yaml) | 原始來源集合；範圍依來源 |
| EC2API | 18 | [AWSEC2API.yaml](AWSEC2API.yaml) | 原始來源集合；範圍依來源 |

