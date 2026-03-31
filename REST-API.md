
* **return Ok(obj)**

底層其實做了類似：

```
JsonSerializer.Serialize(obj)
```

👉 然後把結果寫進 HTTP Response Body

```
return new OkObjectResult(schoolAdminInfo);
```

👉 這個 OkObjectResult 會做兩件事：

HTTP Status Code = 200

**把你的 schoolAdminInfo 序列化成 JSON**

預設是用：

👉 System.Text.Json.JsonSerializer

***
* 將回傳值序例化

**JsonSerializer.Serialize**

```
Console.WriteLine($"[DEBUG] 準備回傳的 JSON: {JsonSerializer.Serialize(schoolAdminInfo)}");
```