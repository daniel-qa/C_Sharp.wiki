LINQ

* 去重

```
// 去重：依 sharedTeacherId 分組，只取第一筆
shares = shares
	.GroupBy(s => s.sharedTeacherId)
	.Select(g => g.First())
	.ToList();
```
LINQ GroupBy 依 key 分組 → 最直覺、最清楚

.First() 確保每組只留一筆 → 你想保留哪筆也可以換 .Last() 或 .OrderBy()

***

* 基本流程

```
連結字串 → 打開 Cosmos DB 的門。

LINQ 查詢 → 告訴門口的守衛你想看什麼條件的資料。

執行查詢 → 守衛去拿資料給你。
```
**LINQ 查詢就像是「建立一個查詢藍圖」，把你想要的條件先寫好，但 Cosmos DB 還沒真正執行。**

**呼叫 ToFeedIterator() + ReadNextAsync() 才會讀 Cosmos DB。**
***

* 用 Parallel.ForEachAsync 平行處理教師 ID
```
var client = _azureCosmos.GetCosmosClient();

await Parallel.ForEachAsync(teacherIds, async (tid, _) =>
{
    try
    {
        var teacher = await client
            .GetContainer(Constant.TEAMModelOS, "Teacher")
            .ReadItemAsync<Teacher>(tid, new PartitionKey("Base"));

        Console.WriteLine($"教師 {tid}：{teacher.Resource.name}");
    }
    catch
    {
        Console.WriteLine($"教師 {tid} 查無資料");
    }
});
```
tid → 單筆教師 ID。

_ → CancellationToken，這裡沒用就用 _。

Parallel.ForEachAsync → 自動平行處理集合中的每個元素。

這樣就不用自己手動 Task.WhenAll，程式更簡潔。

* 範例

```
public async Task<IActionResult> FindSharedTeacher(JsonElement request)
{
    try
    {
        if (!request.TryGetProperty("code", out var code)) return BadRequest();
        if (!request.TryGetProperty("type", out var type)) return BadRequest();
        request.TryGetProperty("volumeId", out var volumeId);

        var client = _azureCosmos.GetCosmosClient();
        var container = client.GetContainer(Constant.TEAMModelOS, "Teacher");

        // 1. 先用 LINQ 取得 Share 資料
        var query = container
            .GetItemLinqQueryable<SharedTeacherInfo>(allowSynchronousQueryExecution: false)
            .Where(x => x.pk == "Share")
            .Where(x => x.code.Contains($"Share-{type.GetString()}-"))
            .Where(x => x.issuer == code.GetString())
            .Where(x => x.volumeId == volumeId.GetString());

        var iterator = query.ToFeedIterator();
        var shares = new List<SharedTeacherInfo>();

        // 取資料
        while (iterator.HasMoreResults)
            shares.AddRange(await iterator.ReadNextAsync());

        // 2. 解析 sharedTeacherId
        foreach (var s in shares)
        {
            s.sharedTeacherId = s.code.StartsWith("Share-share-")
                ? s.code["Share-share-".Length..]
                : s.code;
        }

        // 3. 批次取得所有教師名稱（避免 N+1 查詢）
        var teacherIds = shares
            .Select(s => s.sharedTeacherId)
            .Distinct()
            .ToList();

        var teacherDict = new Dictionary<string, string>();

        await Parallel.ForEachAsync(teacherIds, async (tid, _) =>
        {
            try
            {
                var t = await container.ReadItemAsync<Teacher>(tid, new PartitionKey("Base"));
                teacherDict[tid] = t.Resource.name;
            }
            catch
            {
                teacherDict[tid] = "查無此教師";
            }
        });

        // 4. 填入姓名
        shares.ForEach(s => s.sharedTeacherName = teacherDict[s.sharedTeacherId]);

        return Ok(new { shares, status = 200 });
    }
    catch (Exception ex)
    {
        await _dingDing.SendBotMsg(
            $"OS，{_option.Location}，FindSharedTeacher Error\n{ex.Message}\n{ex.StackTrace}",
            GroupNames.醍摩豆服務運維群組
        );

        return Ok(new { status = 404 });
    }
}
```