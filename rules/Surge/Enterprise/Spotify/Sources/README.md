# Sources（原始來源）

[← 返回上一層](../README.md)

規則數為此平台實際輸出條目；集合數為原始訂閱集合個數（不含衍生總集合），不同集合可能重疊。

Spotify：Spotify 音樂及聲音串流服務。原始規則可能包含第三方依賴。

| 分類 / 入口 | 集合數 |
|---|---:|
| [API（API 端點）（直接訂閱）](API/SpotifyWebAPI.list) | 1 |
| [Attributes（上游屬性子集）（直接訂閱）](Attributes/spotify/spotify--attr-ads.list) | 1 |
| [Authentication（認證）（直接訂閱）](Authentication/SpotifyAuthentication.list) | 1 |
| [Products（產品與服務）（直接訂閱）](Products/SpotifyWebPlayer.list) | 1 |


| 訂閱範圍 | 產出規則數 | 訂閱檔 | 說明 |
|---|---:|---|---|
| 既有主集合 | 30 | [spotify.list](spotify.list) | 原始來源集合；範圍依來源 |
