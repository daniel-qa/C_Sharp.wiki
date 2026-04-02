
* 用 IN 取得多筆符合條件資料

```
SELECT c.id, c.schoolId 
FROM c 
WHERE c.schoolId IN ('school001','school002','school003')
AND ARRAY_CONTAINS(c.roles, 'admin')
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