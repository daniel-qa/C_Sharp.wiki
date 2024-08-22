# HttpClient

## [HttpClient 和 HttpRequestMessage](https://github.com/daniel-qa/C_Sharp/wiki/HttpClient-%E5%92%8C-HttpRequestMessage)


## HttpClient 和 HttpClientHandler 

只使用 **HttpClient**，可進行最基本的 Request 操作

* ex

```
HttpClient client = new HttpClient();

HttpResponseMessage response = client.GetAsync("https://www.google.com").Result; // 使用实际的URL替换

if (response.IsSuccessStatusCode)
{
    string content = response.Content.ReadAsStringAsync().Result;
    Console.WriteLine(content);
}
else
{
    Console.WriteLine($"Response status code is: {(int)response.StatusCode} - {response.StatusCode}");
}
```

使用 **HttpClientHandler** ，則可對 HTTP 客户端行為的細緻控制。它允許您配置各種屬性和方法，從而影響客户端的行為。這包括：

**連接設置** :您可以配置 HttpClientHandler 以使用代理伺服器、設置憑據和控制連接池的大小。
**請求設置** :您可以配置 HttpClientHandler 以控制自動重定向、啟用解壓縮和設置請求標頭。
**響應處理** :您可以配置 HttpClientHandler 以驗證伺服器證書、處理 Cookie 並控制響應緩存。

通過配置這些屬性和方法，您可以自定義 HTTP 客户端的行為以滿足您的特定需求