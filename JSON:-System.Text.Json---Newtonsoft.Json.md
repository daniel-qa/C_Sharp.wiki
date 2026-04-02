
* **資料序列化 + Web API 回傳流程」應用案例** 

> [return Ok(obj)](https://github.com/daniel-qa/C_Sharp/wiki/return-Ok(obj))

* 基本設計

```
{ "weeklyReport": { 
	"school": { "id": "habook",
	"name": "Habook School",
	"city": "Taipei" } 
  }
}
```
***
**JsonElement 本質上是在「延後」並「強制」型別檢查。**

在 C# 的強型別世界中，JsonElement 扮演的是一個 「嚴格的守門員」

**「JsonElement：接收時的萬用包裝（兼容性），存取時的嚴格守門員（強制型別定義）。」**



***

### JsonElement

JsonElement 不是最終的資料, 而是 **一個 JSON 內容的包裝物件**

你要用 **.GetString()、.GetInt32()** 之類的方法，才能**變成真正的 C# 型別**

| JSON 內容   | 你拿到的          | C# 真正型別         |
| --------- | ------------- | --------------- |
| `"hello"` | `JsonElement` | `string`        |
| `123`     | `JsonElement` | `int`           |
| `true`    | `JsonElement` | `bool`          |
| `{}`      | `JsonElement` | 你要自己定義 class 來接 |


