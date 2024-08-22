# HttpClient 和 HttpRequestMessage

## HttpClient

**HttpClient 是 .NET Framework 和 .NET Core 中用于发送 HTTP 请求的强大类**。**它提供了一个简单而强大的 API，可以用来与 Web 服务进行通信**。

以下是关于 HttpClient 的一些重要点：

* **创建实例**：

```
HttpClient httpClient = new HttpClient();
```

* **发送请求**：

```
HttpResponseMessage response = await httpClient.SendAsync(request);
```
**使用 SendAsync 方法可以发送一个异步的 HTTP 请求，并且可以通过参数配置请求的细节，比如请求的类型（GET、POST 等）和内容（如果是 POST 请求）**。

* **释放资源**：

**HttpClient 实现了 IDisposable 接口，因此应在使用完毕后通过 Dispose() 方法释放资源**。通常建议使用完 HttpClient 后及时释放，或**通过 using 语句块来确保资源正确释放**。