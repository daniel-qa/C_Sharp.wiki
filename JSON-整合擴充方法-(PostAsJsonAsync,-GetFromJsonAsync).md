### PostAsJsonAsync

[#](https://learn.microsoft.com/zh-tw/dotnet/standard/serialization/system-text-json/httpclient-extensions)




* **TValue** 是這個方法定義時使用的**泛型類型參數（generic type parameter）**，不是固定的類型，而是一個「**占位符**」，代表「**呼叫時你傳入什麼類型，它就是什麼類型**」。



當你這樣呼叫：

```
csharpJsonElement json = JsonSerializer.Deserialize<JsonElement>(jsonstr);
var response = await httpClient.PostAsJsonAsync(jobStartUrl, json);
```
編譯器看到你傳入 json（類型是 JsonElement），就會自動把 TValue 推斷為 **JsonElement**。等同於你寫：

```
csharpvar response = await httpClient.PostAsJsonAsync<JsonElement>(jobStartUrl, json);
```
換句話說，TValue 可以是任何類型，例如：