
* **DTO（Response Model）**

DTO = Data Transfer Object

不要直接回傳這個型別

```
Dictionary<string, List<(string tmid, string email)>>
```

👉 **請轉成 DTO（Response Model）再回傳**


正確做法（RESTful API 標準）

👉 定義 Response DTO

Step 1：定義 Model

```
public class SchoolAdminResponse
{
    public string schoolId { get; set; }
    public List<AdminInfo> admins { get; set; }
}

public class AdminInfo
{
    public string tmid { get; set; }
    public string email { get; set; }
}
```
Step 2：轉換資料（重點🔥）
```
var result = schoolAdminInfo.Select(kvp => new SchoolAdminResponse
{
    schoolId = kvp.Key,
    admins = kvp.Value.Select(x => new AdminInfo
    {
        tmid = x.tmid,
        email = x.email
    }).ToList()
}).ToList();
```

屬性設定
```
tmid = x.tmid,
email = x.email
```
是在告訴 C#：

**「建立一個新的 AdminInfo 物件，然後把它的屬性 tmid 設成 x.tmid，email 設成 x.email」**

Step 3：回傳

```
return Ok(result);
```

***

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