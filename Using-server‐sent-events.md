# Using server-sent events

[#](https://blackbing.medium.com/%E6%B7%BA%E8%AB%87-server-sent-events-9c81ef21ca8e)


# 與 Server 互動

一般的 get/post request 都是基於 HTTP 的標準根據請求來回覆回應的，一旦回應完成連線就會中斷。但**如果有些更複雜的需求需要讓後端發送訊息給前端**，比較好的方式就是建立 websocket，讓 request 保持連線。

**不過有時候為了一個需求要建立 websocket 會有點麻煩。因此 Server-Sent Events 就是為了這種需求而誕生的**。