# 檢測 Host url

* [Program.cs](https://github.com/daniel-qa/C_Sharp/blob/main/Sample/check_host_url/Program.cs)


* 同步

```
using System;
using System.Net.Http;

class Program
{
    static void Main(string[] args)
    {
        // 定義要檢查的多個網址
        string[] urls = {
            "https://account.teammodel.net",
            "https://www.teammodel.net",
            "https://sokrates.teammodel.org"
        };

        // 逐一檢查每個網址
        foreach (string url in urls)
        {
            CheckUrl(url);
        }
    }

    static void CheckUrl(string url)
    {
        using (HttpClient client = new HttpClient())
        {
            try
            {
                HttpResponseMessage response = client.GetAsync(url).Result;
                if (response.IsSuccessStatusCode)
                {
                    Console.WriteLine($"URL '{url}' is accessible. Status code: {response.StatusCode}");
                }
                else
                {
                    Console.WriteLine($"URL '{url}' is not accessible. Status code: {response.StatusCode}");
                }
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error occurred while checking URL '{url}': {ex.Message}");
            }
        }
    }
}

```