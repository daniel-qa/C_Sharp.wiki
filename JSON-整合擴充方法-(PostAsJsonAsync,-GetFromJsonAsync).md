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


```
// TValue = 你自己定義的 DTO 類別
var response = await httpClient.PostAsJsonAsync(url, new MyRequestDto { Name = "Alice" });

// TValue = anonymous type
var response = await httpClient.PostAsJsonAsync(url, new { name = "Alice", age = 30 });

// TValue = JsonElement
var response = await httpClient.PostAsJsonAsync(url, jsonElement);

// TValue = string（雖然技術上可行，但會把字串本身當成 JSON 值序列化，例如變成 "abc" 帶引號）
var response = await httpClient.PostAsJsonAsync(url, "hello");
```


* **情境：你自己寫的方法也是泛型的**

```
csharppublic async Task<TResponse> SendRequestAsync<TRequest, TResponse>(
    string url, 
    TRequest payload)
{
    var response = await httpClient.PostAsJsonAsync(url, payload);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadFromJsonAsync<TResponse>();
}
```
呼叫端編譯器會自動推斷 TRequest 和 TResponse：

```
csharpvar result = await SendRequestAsync<MyRequestDto, MyResponseDto>(url, myRequest);
```
或者讓編譯器自己推斷：

```
csharpvar result = await SendRequestAsync<JsonElement, JsonElement>(jobStartUrl, json);
```