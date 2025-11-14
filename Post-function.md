前端呼叫


**..\ClientApp\src\api\syllabus.js**

```
	ShareTree: function (data) {
		return post('/teacher/share/to', data)
	},
```

跑到後端 **To** 處理

**..\Controllers\Both\ShareController.cs**

[Route("teacher/share")]

```
[ProducesDefaultResponseType]
[HttpPost("to")]
[Authorize(Roles = "IES")]
[AuthToken(Roles = "teacher,admin")]
public async Task<IActionResult> To(ShareData request)
{

  ...
}
```

C# 的方法名稱在 ASP.NET Core Controller 裡面 大小寫對前端沒有影響

前端呼叫的是 URL /teacher/share/to（小寫 to）

後端用 [HttpPost("to")] 來對應 URL

**方法名稱 To 只是 C# 裡的名字，對路由匹配完全沒影響**

所以大小寫對應原理：

前端 URL → /teacher/share/to

後端 Attribute → [HttpPost("to")]

C# 方法名稱 → To（大寫開頭，符合 C# 命名規範）

✅ 結論：
前端發 POST /teacher/share/to → 一定會跑進 C# 的 To() 方法，
大小寫只是 C# 內部命名規範，路由匹配只看 Attribute 指定的 "to"。