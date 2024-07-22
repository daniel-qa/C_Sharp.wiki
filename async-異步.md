# async 異步

## Task.run 的範例

```
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("Starting...");

        // 使用 Task.Run 将 HTTP 请求移到后台线程
        Task<string> fetchTask = Task.Run(() => FetchDataAsync("https://jsonplaceholder.typicode.com/todos/1"));

        // 这里可以做其他工作，主线程不会被阻塞
        Console.WriteLine("Doing other work on the main thread...");

        // 等待 fetchTask 完成，并获取结果
        string result = await fetchTask;
        Console.WriteLine($"Fetched data: {result}");

        Console.WriteLine("Completed");
    }

    static async Task<string> FetchDataAsync(string url)
    {
        using (HttpClient client = new HttpClient())
        {
            HttpResponseMessage response = await client.GetAsync(url);
            response.EnsureSuccessStatusCode();
            string responseData = await response.Content.ReadAsStringAsync();
            return responseData;
        }
    }
}

```


***

## 执行多个异步操作

如果你希望并发执行多个异步操作，可以使用多个任务并等待它们全部完成。以下示例展示了如何并发执行两个 HTTP 请求：

```
using System;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        Console.WriteLine("Starting...");

        string url1 = "https://api.github.com/repos/dotnet/roslyn";
        string url2 = "https://api.github.com/repos/dotnet/runtime";

        Task<string> task1 = FetchDataAsync(url1);
        Task<string> task2 = FetchDataAsync(url2);

        string[] results = await Task.WhenAll(task1, task2);

        Console.WriteLine("Fetched data from both URLs");
        Console.WriteLine("Result from url1:");
        Console.WriteLine(results[0]);
        Console.WriteLine("Result from url2:");
        Console.WriteLine(results[1]);

        Console.WriteLine("Completed");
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

* 解释

1 . **并发执行**：

**使用 Task<string> 类型的变量 task1 和 task2 来启动两个异步操作**。

**使用 Task.WhenAll(task1, task2) 等待所有任务完成**。

2 . 等待所有任务：

```
await Task.WhenAll(task1, task2) 
```
会等待所有任务完成，然后返回一个结果数组。

结果数组 results 包含每个任务的返回值。

### 线程与上下文

1 . 3单线程异步：

await 的执行不会创建新线程，而是利用现有的线程执行异步操作。
在大多数情况下，await 会恢复到原来的执行上下文（例如 UI 线程）。


2 . **多线程并发**：

**如果需要并行计算或 I/O 操作，可以显式使用多个线程**，但这通常通过并发编程模型（如 **Task.Run**）来实现。

* Task.Run 示例：

```
Task<string> task1 = Task.Run(() => FetchDataAsync(url1));
Task<string> task2 = Task.Run(() => FetchDataAsync(url2));
```
通过理解这些机制，你可以更有效地编写异步代码，利用 C# 提供的强大并发和异步编程模型。


## Task.Run

用途：在后台线程池线程中执行 CPU 密集型或长时间运行的工作。

场景：当你有需要在后台线程中执行的工作时，可以使用 Task.Run。例如，**将计算密集型工作从 UI 线程卸载到后台线程，以保持 UI 响应**。

***

## 只使用 await ，還是順序執行，但不會把資源全佔住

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

await 关键字的主要功能是等待异步操作完成而不阻塞线程。

**使用 await 可以使代码看起来像是同步的，但实际上它是异步的，能够保持应用程序的响应性**。

**await 必须在标记为 async 的方法中使用，async 方法可以返回 Task 或 Task<TResult>**，或在特殊情况下返回 void（通常在事件处理程序中使用）。

通过使用 await，你可以编写高效的异步代码，保持应用程序的高响应性，同时避免传统的异步编程模型中的复杂性。