
## 網路與 API

[Post function](https://github.com/daniel-qa/C_Sharp/wiki/Post-function)

## 資料操作與集合處理

 [LINQ](https://github.com/daniel-qa/C_Sharp/wiki/LINQ)

## 物件導向 OOP	
 
 [繼承 Inheritance](https://github.com/daniel-qa/C_Sharp/wiki/%E7%B9%BC%E6%89%BF-Inheritance)

### 類別設計相關	

 Class、屬性 Properties、建構子 Constructor

### 類別擴展方式	

  透過繼承新增欄位 (不修改原類別)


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




***
* [建立並執行簡易的 C# 主控台應用程式 (開始使用 C#，第 2 部分)](https://learn.microsoft.com/zh-tw/training/paths/get-started-c-sharp-part-2/?source=recommendations)

## {} 的返回數值

* C# {} 插值语法只能返回字符串，不能直接嵌入复杂类型。

✅ JsonSerializer.Serialize(obj) 返回 JSON 字符串，而不是 JSON 数组。

如果 {} 内部的表达式是一个对象，它会**自动调用 ToString() 方法**。

✅ 要传递数组，应该用 WithParameter，而不是 JsonSerializer.Serialize。