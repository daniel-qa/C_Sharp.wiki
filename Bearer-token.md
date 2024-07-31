# Bearer token


如果你需要在發送 HTTP 請求時添加帶有 "Bearer" token 的授權標頭，可以這樣做：

1 生成或獲取你的 Bearer token。

2 在 HttpClient 的請求標頭中設置 Authorization 標頭。

以下是一個簡單的範例，展示如何在 POST 請求中使用 Bearer token：

```
using System;
using System.Net.Http;
using System.Text;
using System.Threading.Tasks;

public class Program
{
    public static async Task Main(string[] args)
    {
        using (HttpClient client = new HttpClient())
        {
            var url = "https://your-api-url.com";
            var content = new StringContent("{ \"key\": \"value\" }", Encoding.UTF8, "application/json");
            var token = "your_bearer_token"; // 替換成你的 Bearer token

            // 設置 Authorization 標頭
            client.DefaultRequestHeaders.Authorization = new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", token);

            // 發送 POST 請求
            HttpResponseMessage response = await client.PostAsync(url, content);

            // 確認回應是否成功
            if (response.IsSuccessStatusCode)
            {
                string responseString = await response.Content.ReadAsStringAsync();
                Console.WriteLine("回應內容: " + responseString);
            }
            else
            {
                Console.WriteLine("HTTP 請求失敗，狀態碼: " + response.StatusCode);
            }
        }
    }
}
```

在這個範例中：

建立一個 HttpClient 物件。

定義請求的 URL 和內容。

設置 Authorization 標頭，使用 Bearer token。

使用 client.PostAsync 發送 POST 請求。

使用 await 等待請求完成並取得 HttpResponseMessage 物件。

檢查回應是否成功，並讀取回應內容。

這樣可以確保你的 HTTP 請求包含正確的授權標頭。