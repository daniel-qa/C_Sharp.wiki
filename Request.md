# Request

## 說明

* Newtonsoft.Json，用 NuGet 安裝

* post的 response ，要反序例化的拆解，要自定義 PostResponse 的 class 結構


## Get,Post 範例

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