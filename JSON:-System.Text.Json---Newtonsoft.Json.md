* 基本設計

```
{ "weeklyReport": { 
	"school": { "id": "habook",
	"name": "Habook School",
	"city": "Taipei" } 
  }
}
```

### JsonElement

JsonElement 不是最終的資料, 而是 **一個 JSON 內容的包裝物件**

你要用 **.GetString()、.GetInt32()** 之類的方法，才能**變成真正的 C# 型別**

| JSON 內容   | 你拿到的          | C# 真正型別         |
| --------- | ------------- | --------------- |
| `"hello"` | `JsonElement` | `string`        |
| `123`     | `JsonElement` | `int`           |
| `true`    | `JsonElement` | `bool`          |
| `{}`      | `JsonElement` | 你要自己定義 class 來接 |


