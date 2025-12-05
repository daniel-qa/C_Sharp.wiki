
Roslyn 本身是 C# 和 VB.NET 的編譯器平台，所以它是語言層級的東西，不是 ASP.NET 特有的。

C# / VB.NET → Roslyn 直接編譯這些語言，做語法檢查、型別檢查、生成 IL。

ASP.NET / ASP.NET Core → 只是使用 C# 作為程式語言的應用框架，所以你在 ASP.NET 裡寫的程式碼，底層仍然是 Roslyn 幫你編譯的。

***

* C#：你的工具箱（語言 + 規則）

* .NET / CLR：工作台（執行環境 + 基礎工具）

* ASP.NET Core：高級工作台套件（直接幫你搭好 HTTP、MVC、API 流程）

***

### 什麼「try + 空 catch」會造成 VS 大爆炸

假設方法長這樣：

```
public IActionResult GetSomething()
{
    try
    {
        return Ok("hello");
    }
    catch (Exception ex)
    {
        // 什麼都沒寫
    }
}
```

因為 catch 裡沒有 return，整個方法對編譯器來說變成：

有些 code path 有回傳

有些 code path 沒回傳

編譯器不知道你到底會不會回傳

**這時候 Roslyn 會「沒辦法正確建立整個語法樹」**

**尤其又遇到 #if !DEBUG 時，整個 analyzer 會直接亂掉 → 噴出完全不相干的錯誤。**

* 正確修法（任選一個）

```
catch (Exception ex) {
	return BadRequest();
	await _dingDing.SendBotMsg($"评测打包异常{ex.Message}\n{ex.StackTrace}", GroupNames.成都开发測試群組);
}
```


***

**1. catch 補 return（最簡單）**

```
catch (Exception ex)
{
    return BadRequest(ex.Message);
}
```

**2. catch 裡 throw;（保留堆疊）**

```
catch
{
    throw;
}
```

**3. 把錯誤統一移到外面（最乾淨）**

```
public IActionResult GetSomething()
{
    try
    {
        // your logic
        return Ok();
    }
    catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```