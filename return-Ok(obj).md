**🧠 return Ok(obj)**

= 把 obj 丟給 ASP.NET Core

👉 由框架決定「怎麼轉成 HTTP 回應」

🔹 誰決定 JSON / XML？

不是 Ok()，而是：

👉 Content Negotiation（內容協商）

**根據 request 的：**

**Accept: application/json / application/xml**

👉 選擇對應格式輸出

🔹 一句話記住

**Ok(obj) 不負責格式**

**👉 框架（Formatter）才負責序列化與輸出**


### return Ok(obj) 等同於

```
var json = JsonSerializer.Serialize(obj);

return new HttpResponse
{
    StatusCode = 200,
    ContentType = "application/json",
    Body = json
};
```

**JsonSerializer.Serialize(obj) 回傳的就是 string 型別**