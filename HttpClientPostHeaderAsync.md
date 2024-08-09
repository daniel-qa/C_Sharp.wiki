# HttpClientPostHeaderAsync

* 範例


> 呼叫

```

       string strApiUrl = MainWindow.cs2APIInfo.ApiHostIP + "/oauth2/profile";           

	// login Param
	CoreService2LoginParam loginParam = new CoreService2LoginParam
	{
		grant_type = "get",
		client_id = "917d02f2-5b91-404e-a71d-7bdd926ddd81",
		id_token = ApiResult.id_token,
		nonce = "12312233"      //ClientSecert
	};

	HttpContent content = new StringContent(JsonConvert.SerializeObject(loginParam), Encoding.UTF8, "application/json");
	CancellationTokenSource cts = new CancellationTokenSource();
	CancellationToken token = cts.Token;


	var rult = MyIesClass.HttpClientPostHeaderAsync(strApiUrl, content, "X-Auth-IdToken", ApiResult.id_token, token).Result;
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
