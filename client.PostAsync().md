# client.PostAsync()

**client.PostAsync() 是 .NET 中 HttpClient 類的一個方法，用來異步發送 HTTP POST 請求**。

這個方法非常適合用於需要將數據提交到網絡服務器的情況，比如提交表單數據、上傳文件等。下面是對 client.PostAsync() 方法的詳細說明：

## 基本用法

```
public Task<HttpResponseMessage> PostAsync(string requestUri, HttpContent content);
public Task<HttpResponseMessage> PostAsync(Uri requestUri, HttpContent content);
public Task<HttpResponseMessage> PostAsync(string requestUri, HttpContent content, CancellationToken cancellationToken);
public Task<HttpResponseMessage> PostAsync(Uri requestUri, HttpContent content, CancellationToken cancellationToken);
```