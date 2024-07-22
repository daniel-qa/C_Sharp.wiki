# Status Code

```
using System;
using System.Net;
using System.Net.Http;

class Program
{
    static void Main(string[] args)
    {
        HttpClient client = new HttpClient();
        HttpResponseMessage response = client.GetAsync("你的URL").Result; // 使用实际的URL替换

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
}

```
