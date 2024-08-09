# HttpClientPostHeaderAsync

* 範例


> 呼叫

1 . 先組 API url

2 . 再組輸入參數的 content

3 . 呼叫 HttpClientPostHeaderAsync ，再把再加入 header 的 token 傳入

4 . 回傳 Response 字串 rult ,  

5 . 再把 rult 反序例化，取得 json 字串

```
string strApiUrl = MainWindow.cs2APIInfo.ApiHostIP + "/oauth2/profile";  
ProfileInfoParam  myApiResult = new  ProfileInfoParam();

// login Param
CoreService2LoginParam loginParam = new CoreService2LoginParam
{
	grant_type = "get",
	client_id = "789456136131698test",
	id_token = ApiResult.id_token,
	nonce = "12312233"      //ClientSecert
};

HttpContent content = new StringContent(JsonConvert.SerializeObject(loginParam), Encoding.UTF8, "application/json");

CancellationTokenSource cts = new CancellationTokenSource();
CancellationToken token = cts.Token;

var rult = MyIesClass.HttpClientPostHeaderAsync(strApiUrl, content, "X-Auth-IdToken", ApiResult.id_token, token).Result;


// 反序例化，取得 json 字串
if (rult.statusCode == HttpStatusCode.OK)
     myApiResult = JsonConvert.DeserializeObject<ProfileInfoParam>(rult.responseStr);
       
```

> HttpClientPostHeaderAsync

```
    public async static Task<HttpReqRult> HttpClientPostHeaderAsync(string strAPIUrl, HttpContent content, string HeaderName, string HeaderValue, CancellationToken cancellationToken)
    {
        HttpReqRult httpRult = new HttpReqRult();
        string responString = string.Empty;
        using (var httpClientHandler = new HttpClientHandler())
        {
            httpClientHandler.ServerCertificateCustomValidationCallback = (message, cert, chain, errors) => { return true; };
            using (var client = new HttpClient(httpClientHandler))
            {
                client.DefaultRequestVersion = new Version(2, 0);
                client.DefaultRequestHeaders.Add(HeaderName, HeaderValue);
                if (!string.IsNullOrEmpty(CoreService2.accessTokenDynamic))
                {
                    client.DefaultRequestHeaders.Add("Authorization", "Bearer " + CoreService2.accessTokenDynamic);                 
                }
                
				// Client.PostAsync
				Task<HttpResponseMessage> responseB = client.PostAsync(strAPIUrl, content, cancellationToken);
				
                try
                {
                    HttpResponseMessage responB = responseB.Result;
                    responB.Content.Headers.ContentType = new MediaTypeHeaderValue("application/json");
                    responString = await responB.Content.ReadAsStringAsync();
                    httpRult.statusCode = responseB.Result.StatusCode;
                    httpRult.responseStr = responString;                 
                    
					string headerName = HeaderName;
                    string headerValue = HeaderValue;
                    if (httpRult.statusCode != HttpStatusCode.OK)
                    {
                        string cnt = content.ReadAsStringAsync().Result;
                        StringBuilder sb = new StringBuilder();
                        sb.Append(httpRult.statusCode.ToString() + " <= " + strAPIUrl + Environment.NewLine);
                        sb.Append("responString : " + responString + Environment.NewLine);
                        sb.Append("HeaderName : " + headerName + Environment.NewLine + "HeaderValue : " + headerValue + Environment.NewLine);
                        sb.Append("HttpContent : " + cnt + Environment.NewLine);
                        sb.Append("bear : " + CoreService2.accessTokenDynamic + Environment.NewLine);                    
                    }
                }
                catch (Exception e)
                {
                
                }
            }
        }
        return httpRult;
    }
```
