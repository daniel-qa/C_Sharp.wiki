# Request

## 同步 post 的作法

[**client.PostAsync()**](https://github.com/daniel-qa/C_Sharp/wiki/client.PostAsync())

[Bearer token](https://github.com/daniel-qa/C_Sharp/wiki/Bearer-token)

* 原先異步的作法
```
Task<HttpResponseMessage> responseB = client.PostAsync(strAPIUrl, content, cancellationToken);
```

* 同步的作法

```
HttpResponseMessage responseB = client.PostAsync(strAPIUrl, content, cancellationToken).Result;
```

拿掉 Task 前綴，最後加上 Result 結尾

* [**CancellationToken**](https://github.com/daniel-qa/C_Sharp/wiki/CancellationToken)

```
CancellationTokenSource cts = new CancellationTokenSource();
CancellationToken token = cts.Token;
```

CancellationToken 是一个用来传播取消操作的通知机制，在处理异步操作时非常有用。使用 CancellationToken 可以允许你在异步操作进行过程中取消操作，比如取消HTTP请求。



***
## Get,Post 範例

* Newtonsoft.Json，用 NuGet 安裝

* post的 response ，要反序例化的拆解，要自定義 PostResponse 的 class 結構

```
using System;
using System.Net.Http;
using System.Text;
using Newtonsoft.Json;

namespace Request_Demo
{
    internal class Program
    {
        static void Main(string[] args)
        {
            // Get
            //string url = "https://www.google.com";
            //GetRequest(url);

            string url = "https://jsonplaceholder.typicode.com/posts";
            string jsonData = "{ \"title\": \"foo\", \"body\": \"bar\", \"userId\": 1 }";
            PostRequest(url, jsonData);

            Console.ReadKey();

        }

        // Get
        public static void GetRequest(string url)
        {
            using (HttpClient client = new HttpClient())
            {
                HttpResponseMessage response = client.GetAsync(url).Result;

                if (response.IsSuccessStatusCode)
                {
                    string data = response.Content.ReadAsStringAsync().Result;
                    Console.WriteLine(data);
                }
                else
                {
                    Console.WriteLine($"Failed to get data, status code: {response.StatusCode}");
                }
            }
        }

        // Post
        public static void PostRequest(string url, string jsonData)
        {
            using (HttpClient client = new HttpClient())
            {
                var content = new StringContent(jsonData, Encoding.UTF8, "application/json");

                HttpResponseMessage response = client.PostAsync(url, content).Result;

                if (response.IsSuccessStatusCode)
                {
                    string responseData = response.Content.ReadAsStringAsync().Result;
                    Console.WriteLine("Response Data: " + responseData);

                    // 反序列化 JSON 回應
                    PostResponse postResponse = JsonConvert.DeserializeObject<PostResponse>(responseData);
                    Console.WriteLine($"Title: {postResponse.Title}");
                    Console.WriteLine($"Body: {postResponse.Body}");
                    Console.WriteLine($"UserId: {postResponse.UserId}");
                    Console.WriteLine($"Id: {postResponse.Id}");
                }
                else
                {
                    Console.WriteLine($"Failed to post data, status code: {response.StatusCode}");
                }
            }
        }
    }

    public class PostResponse
    {
        public string Title { get; set; }
        public string Body { get; set; }
        public int UserId { get; set; }
        public int Id { get; set; }
    }

}

```

## 優點

**協作取消：允許多個任務和線程協作處理取消操作**。

**提高響應能力：使應用程序能夠快速響應用戶的取消請求，從而提高用戶體驗**。

**資源管理：有助於及時釋放資源，避免不必要的計算和內存使用**。

總之，**CancellationToken 是一個強大的工具，在需要靈活處理取消操作的場景中特別有用**。
