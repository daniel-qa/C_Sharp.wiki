
* 用 IN 取得多筆符合條件資料

```
SELECT c.id, c.schoolId 
FROM c 
WHERE c.schoolId IN ('school001','school002','school003')
AND ARRAY_CONTAINS(c.roles, 'admin')
```
* **Task.WhenAll 的本質**

await Task.WhenAll(tasks);

```
功能：同時等待多個非同步 Task 完成。
輸入：一個 IEnumerable<Task>，也就是你事先建立好的多個非同步工作。
```
效果：
```
併發執行：所有 Task 同時發送，不是逐一等待。
等待完成：直到所有 Task 完成後才繼續程式流程。
例外聚合：如果其中任何一個 Task 發生例外，Task.WhenAll 會把所有例外收集成 AggregateException 並拋出。
```

```
var tasks = schIds.Select(async schId =>
{
    // 查詢單分區的 Cosmos DB
});
```
await Task.WhenAll(tasks);

步驟拆解：

```
schIds.Select(...)：對每個學校建立一個 非同步 Task，查詢該學校管理員。
這些 Task 立刻「準備就緒」，但還沒執行完。
await Task.WhenAll(tasks)：
所有 Task 同時開始 Cosmos DB 查詢
避免傳統「for-loop await」逐一查詢 → 節省總等待時間
完成後，schoolAdminTmids 字典已經包含所有學校的結果
```
***
* **Task.WhenAll**
```
// 取得每間學校的校級管理員
// 使用 ConcurrentDictionary 確保執行緒安全
var schoolAdminTmids = new ConcurrentDictionary<string, List<string>>();

// 1. 建立所有 Task 的清單
var tasks = schIds.Select(async schId =>
{
    List<string> adminTmids = new List<string>();
    string querySql = "SELECT value(c.id) FROM c join A1 in c.roles where A1 in ('admin')";
    
    // 這裡維持原有的單分區精確查詢
    var iterator = client.GetContainer(Constant.TEAMModelOS, Constant.School)
        .GetItemQueryIterator<string>(
            queryText: querySql, 
            requestOptions: new QueryRequestOptions { PartitionKey = new PartitionKey($"Teacher-{schId}") }
        );

    while (iterator.HasMoreResults)
    {
        var response = await iterator.ReadNextAsync();
        adminTmids.AddRange(response);
    }

    if (adminTmids.Any())
    {
        schoolAdminTmids[schId] = adminTmids;
    }
});

// 2. 同時併發發送所有請求
await Task.WhenAll(tasks);
```


***

* **Cosmos DB Fan-out 的場景**

Fan-out 在 Cosmos DB 裡通常指 查詢或事件被分散到多個分區或消費者 的過程。主要有兩種情境：

(A) 跨分區查詢 (Cross-Partition Query)

什麼情況會發生：

**你對容器查詢時 沒有指定 Partition Key。**

內部運作：

Cosmos DB 會對所有分區「fan-out」，把查詢分發到每個分區去抓資料，然後把結果彙總回來。

影響：

```
會消耗更多 RU（Request Unit）
延遲增加
```

優化方法：

```
儘量指定 Partition Key
避免全分區掃描
```
***

* **效能陷阱：跨分區查詢 (The "Fan-out" Issue)**

這是在 Cosmos DB 中最需要注意的地方：

**現象：若 schoolId 不是該 Container 的 Partition Key (PK)，資料庫必須「廣播」到所有分區去尋找這三所學校，這被稱為 Fan-out。**

後果：消耗的 RU (Request Units) 會非常高，且當資料量大時，反應速度會變慢。

修正建議：查詢條件應對準物理 PK（例如：pk IN ('Teacher-school001', ...)）。

3. 專家級優化建議 (Vibe Coding 實作)
在 Vibe Coding 的思維中，如果已知這三個 schoolId，我們會考慮：

更高效的做法：改用 分類 5 的 Task.WhenAll 配合 ReadItemAsync 進行「並行點讀取」。

優點：繞過查詢引擎，每筆固定 1.0 RU，延遲最低，是分散式資料庫中最省錢且最快的專業寫法。

***