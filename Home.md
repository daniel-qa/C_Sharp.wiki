# C SHARP

## {} 的返回數值

* C# {} 插值语法只能返回字符串，不能直接嵌入复杂类型。

✅ JsonSerializer.Serialize(obj) 返回 JSON 字符串，而不是 JSON 数组。

如果 {} 内部的表达式是一个对象，它会**自动调用 ToString() 方法**。

✅ 要传递数组，应该用 WithParameter，而不是 JsonSerializer.Serialize。