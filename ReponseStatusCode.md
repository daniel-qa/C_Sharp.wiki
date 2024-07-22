# Status Code


* url 無法訪問時，會直接報錯，進 try catch

* **只是設定不能直接訪問的 url** ，則 **response.IsSuccessStatusCode** 會是 **False** , **response.StatusCode** 會是 **NotFound**

* 可以正常訪問 url，response.StatusCode 會是 OK

## 調用元件 

**HttpClient, HttpResponseMessage** 



```
using System;
using System.Net.Http;

namespace StatusCode
{
    internal class Program
    {
        static void Main(string[] args)
        {
            try
            {
                HttpClient client = new HttpClient();
                HttpResponseMessage response = client.GetAsync("https://api.demo.net").Result; // 使用实际的URL替换

                if (response.IsSuccessStatusCode)
                {
                    string content = response.Content.ReadAsStringAsync().Result;

                    if (content.Trim().Equals("ok", StringComparison.OrdinalIgnoreCase))
                    {
                        Console.WriteLine("Response content is 'ok'.");
                    }
                    else
                    {
                        Console.WriteLine($"Response content is: {content}");
                    }
                }
                else
                {
                    Console.WriteLine($"Response status code is: {(int)response.StatusCode} - {response.StatusCode}");
                }
            }
            catch (HttpRequestException e)
            {
                Console.WriteLine($"Request error: {e.Message}");
            }
            catch (Exception e)
            {
                Console.WriteLine($"An error occurred: {e.Message}");

            }
        }
    }
}


```
