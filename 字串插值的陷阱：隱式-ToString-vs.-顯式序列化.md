**字串 ≠ 可用資料格式**

來看三種「都是 string」但本質不同的東西👇

### 1️⃣ ToString（描述字串）

```
var obj = new { Name = "Tom" };
obj.ToString();
```
👉 結果：

```
{ Name = Tom }
```

**✔ 是 string**

**❌ 不是標準格式（不能解析）**

### 2️⃣ JSON（結構化字串）


```
JsonSerializer.Serialize(obj);
```

👉 結果：

```
{"Name":"Tom"}
```

**✔ 是 string**

**✔ 有結構、可反序列化**

### 3️⃣ 純文字

```
"Hello World"
```
**✔ 是 string**

**❌ 沒結構**



* **核心觀念（這句要記）**

**🧠 string 只是「容器」**

**真正重要的是「裡面的格式/語意」**


**可以把 string 想成：**

📦 一個箱子

裡面可以裝：

```
📝 人看的說明（ToString）
📦 JSON（系統資料）
🧾 XML
🗑️ 亂碼
```

👉 箱子一樣，但內容完全不同

* **為什麼很多人會搞混？**

因為：

```
Console.WriteLine(obj);
```

👉 背後其實是：

```
obj.ToString()
```

看起來「好像可以用」

**但其實只是印出來好看而已**

🔹 一句話收斂

✅ ToString() → 回傳 string（沒錯）
❗ 但只是「描述」，不是「資料格式」

***

* **1 . {} 字串插值的本質**

```
var obj = new { Name = "Tom", Age = 18 };

var result = $"User: {obj}";
Console.WriteLine(result);
```

👉 輸出：

```
User: { Name = Tom, Age = 18 }
```

重點
{obj} 其實等同：

```
obj.ToString()
```
**不是 JSON！只是 C# 預設字串**

* **2 . 用 JsonSerializer.Serialize**

```
using System.Text.Json;

var obj = new { Name = "Tom", Age = 18 };

var json = JsonSerializer.Serialize(obj);

Console.WriteLine(json);
```

👉 輸出：

```
{"Name":"Tom","Age":18}
```

重點

**✔ 這才是真 JSON**

**❗ 但「型別是 string」**

***

## {} 的返回數值

* **C# {} 插值语法只能返回字符串，不能直接嵌入复雜类型**。

✅ JsonSerializer.Serialize(obj) 返回 JSON 字符串，而不是 JSON 数组。

如果 {} 内部的表达式是一个对象，它会**自动调用 ToString() 方法**。

✅ 要傳遞數組，应该用 WithParameter，而不是 JsonSerializer.Serialize。