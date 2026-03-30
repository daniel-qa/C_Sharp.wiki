[#](https://learn.microsoft.com/zh-tw/dotnet/api/system.collections.generic.list-1?view=net-8.0)

**List<T> 在記憶體中就像一個可以自動伸縮的置物櫃，這與固定大小的「陣列」不同：**

* List Ex

```
using System;
using System.Collections.Generic;
using System.Linq; // 為了使用 LINQ 擴充方法

// 1. 宣告與初始化 (使用您偏好的 C# 9.0+ 語法)
List<string> schIds = new();

// 2. 新增資料 (Add & AddRange)
schIds.Add("TP-01"); // 台北一校
schIds.Add("TP-02"); // 台北二校
schIds.Add("KH-01"); // 高雄一校

// 3. 遍歷資料 (foreach)
Console.WriteLine("目前的學校清單：");
foreach (var id in schIds)
{
    Console.WriteLine($"- {id}");
}

// 4. 基本操作：檢查與移除
if (schIds.Contains("TP-01"))
{
    Console.WriteLine("找到台北一校！");
}

// 5. 進階：使用 LINQ 進行篩選 (對應您目錄中的第 4 點)
// 找出所有以 "TP" 開頭的 ID
var taipeiSchools = schIds.Where(id => id.StartsWith("TP")).ToList();
```