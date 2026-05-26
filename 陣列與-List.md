[#](https://learn.microsoft.com/zh-tw/dotnet/api/system.collections.generic.list-1?view=net-8.0)

```
陣列與 List
├─ 一維陣列 (e.g., double[])
├─ 多維陣列 (e.g., double[,]) 
└─ 鋸齒陣列 (e.g., double[][])
```
* **多維陣列**

**double[,] 是 C# 的：*

二維陣列（Two-Dimensional Array）

表示：

```
double[,] matrix
```

意思是：

**「由 double 組成的矩陣型陣列」**

📦 結構概念

```
double[,]
=
[
  [1.1, 2.2, 3.3],
  [4.4, 5.5, 6.6]
]
```

像數學矩陣：

row × column

🧠 宣告方式

建立 2x3 矩陣

```
double[,] scores = new double[2,3];
```

意思：

2 rows

3 columns

✍️ 賦值

```
scores[0,0] = 95.5;
scores[0,1] = 88.2;
scores[1,2] = 76.4;
```
📖 讀取

```
Console.WriteLine(scores[0,1]);
```


***

##  陣列與 List

### Dictionary / HashSet / Queue / Stack

### IEnumerable / IEnumerator

###  LINQ

* LINQ to Objects

* LINQ to SQL / EF Core

* [LINQ to Cosmos DB](https://github.com/daniel-qa/C_Sharp/wiki/LINQ-to-Cosmos-DB)

* 常用操作: Select, Where, OrderBy, GroupBy, Join

### 泛型 Generic Collection: List<T>, Dictionary<TKey,TValue>



***

* 創建每間學校的專屬資料

```
List<WeeklyReport> weeklyReports = new List<WeeklyReport>();

foreach (var schId in schIds)
{
	WeeklyReport report = new WeeklyReport
	{
		id = schId
	};
	weeklyReports.Add(report);
}
```


```
// 週報資料欄位
internal class WeeklyReport
{
    public string id { get; set; }           // 學校 id
    public string name { get; set; }         // 學校名稱

    // 每日平均數據
    public double averageTeachersPerDay { get; set; }
```

***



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

* **使用 Index 存取資料**

**不論是 List 還是 Array，存取語法完全相同，都是使用中括號 []：**

```
List<string> schIds = new() { "TP-01", "KH-02", "TC-03" };

// 讀取第一個元素 (Index 0)
string firstSchool = schIds[0]; // 結果: "TP-01"

// 修改第二個元素 (Index 1)
schIds[1] = "KH-99"; 

// 取得最後一個元素 (C# 8.0+ 語法糖)
string lastSchool = schIds[^1];
```