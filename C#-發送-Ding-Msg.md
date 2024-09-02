# C# 發送 Ding Msg

[#](https://github.com/aliyun/dingtalk-sdk/tree/master/dingtalk/csharp)

呼叫範例(使用 DingTalkHelper Class)

```
private void Button_Click(object sender, RoutedEventArgs e)
{

    string accessToken = "tes-token-xxxx"; // Test

    string message = "HiTeach Agnet, Hello, this is a message from C#!";
    bool isAtAll = true; // 设置是否 @ 所有人

    bool success = DingTalkHelper.SendDingTalkMessage(accessToken, message, isAtAll);

    if (success)
    {
        Console.WriteLine("Message sent successfully!");
    }
    else
    {
        Console.WriteLine("Failed to send message.");
    }

}

 // DingTalkHelper
 public class DingTalkHelper
 {
     // 使用同步方式的函数名称建议不要带 "Async" 后缀
     public static bool SendDingTalkMessage(string accessToken, string message, bool isAtAll)
     {
         string webhookUrl = $"https://oapi.dingtalk.com/robot/send?access_token={accessToken}";

         var content = new
         {
             msgtype = "text",
             text = new
             {
                 content = message
             },
             at = new
             {
                 is_at_all = isAtAll
             }
         };

         using (var client = new HttpClient())
         {
             var jsonMessage = JsonConvert.SerializeObject(content);
             var httpContent = new StringContent(jsonMessage, Encoding.UTF8, "application/json");

             try
             {
                 // 使用同步方式调用异步方法
                 var response = client.PostAsync(webhookUrl, httpContent).GetAwaiter().GetResult();

                 if (response.IsSuccessStatusCode)
                 {
                     Console.WriteLine("Message sent successfully!");
                     return true;
                 }
                 else
                 {
                     Console.WriteLine($"Failed to send message. Status code: {response.StatusCode}");
                     return false;
                 }
             }
             catch (Exception ex)
             {
                 Console.WriteLine($"An error occurred: {ex.Message}");
                 return false;
             }
         }
     }
 }
```




***

## Alibaba Cloud dingtalk SDK for C#

* Installation

Nuget

```
dotnet add package AlibabaCloud.SDK.Dingtalk
```