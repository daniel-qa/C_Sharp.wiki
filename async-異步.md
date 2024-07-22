# async 異步

**await 关键字在 C# 中的主要功能是等待一个异步操作完成。**

使用 await 可以在不阻塞线程的情况下暂停方法的执行，直到异步操作完成，然后继续执行后续的代码。

* await 关键字的功能
等待异步操作完成：

* **await 用于等待一个返回 Task 或 Task<TResult> 的异步方法**。

**当遇到 await 关键字时，方法会暂停执行，等待异步操作完成。**

1. 不阻塞线程：

2. await 不会阻塞线程，它会让出线程资源，使其可以处理其他工作。
这对于保持应用程序的响应性特别重要，比如在 GUI 应用程序中，避免 UI 线程被阻塞。

3. 恢复上下文：

在等待的任务完成后，await 会继续执行后续代码，并恢复到原来的执行上下文。

**这意味着，如果在 UI 线程中等待，完成后也会在 UI 线程中继续执行**。



* 示例代码

以下是一个简单的示例，展示如何使用 await 关键字：

```
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        string url = "https://api.github.com/repos/dotnet/roslyn";
        string result = await FetchDataAsync(url);
        Console.WriteLine(result);
    }

    static async Task<string> FetchDataAsync(string url)
    {
        using (HttpClient client = new HttpClient())
        {
            client.DefaultRequestHeaders.UserAgent.ParseAdd("Mozilla/5.0 (compatible; GrandCircus/1.0)");
            HttpResponseMessage response = await client.GetAsync(url);
            response.EnsureSuccessStatusCode();
            string responseData = await response.Content.ReadAsStringAsync();
            return responseData;
        }
    }
}
```