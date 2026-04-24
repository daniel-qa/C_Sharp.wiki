LINQ 是用來統一、簡化、強型別地操作各種資料來源。

```
Where()
Select()
```
這些都是回傳：

**IEnumerable<T>**

👉 代表「一個可列舉的序列」，不是實際資料容器

***

* 它到底解決了哪些問題？

1️⃣ 資料處理寫法太亂（for / if 地獄）

❌ 傳統寫法
```
var result = new List<int>();
foreach (var n in numbers)
{
    if (n > 10)
    {
        result.Add(n * 2);
    }
}
```
👉 問題：

可讀性差

邏輯分散

很難一眼看出「你到底在幹嘛」

✅ LINQ

```
var result = numbers
    .Where(n => n > 10)
    .Select(n => n * 2);
```
👉 直接變成：

過濾 → 轉換

***
LINQ to Objects 是什麼

一句話版本：
👉 用 LINQ 去操作「記憶體中的集合」（例如 List、Array）

也就是：

資料已經在 RAM → 用 LINQ 查