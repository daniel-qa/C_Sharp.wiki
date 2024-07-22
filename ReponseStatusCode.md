# Status Code

```
using System;
using System.Net;
using System.Net.Http;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        HttpClient client = new HttpClient();
        HttpResponseMessage response = await client.GetAsync("你的URL"); // 使用实际的URL替换

        if (response.IsSuccessStatusCode)
        {
            string content = await response.Content.ReadAsStringAsync();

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
