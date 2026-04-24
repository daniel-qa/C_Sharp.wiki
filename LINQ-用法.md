```
// 重新查詢學校資訊，包含 period 的所有欄位（使用 JOIN 展開 period 陣列）
List<dynamic> schoolPeriodsInfo = new();
await foreach (var item in cosmosClient.GetContainer(Constant.TEAMModelOS, "School").GetItemQueryStreamIteratorSql(
	queryText: $"select c.id, c.name, A0 as period FROM c join A0 in c.period where c.areaId='{areaId}'", 
	requestOptions: new QueryRequestOptions() { PartitionKey = new PartitionKey("Base") }))
{
	using var json = await JsonDocument.ParseAsync(item.Content);
	if (json.RootElement.TryGetProperty("_count", out JsonElement count) && count.GetUInt16() > 0)
	{
		var docs = json.RootElement.GetProperty("Documents").EnumerateArray();
		while (docs.MoveNext())
		{
			JsonElement doc = docs.Current;
			var periodObj = doc.GetProperty("period");
			schoolPeriodsInfo.Add(new
			{
				id = doc.GetProperty("id").GetString(),
				name = doc.GetProperty("name").GetString(),
				periodId = periodObj.TryGetProperty("id", out JsonElement pid) ? pid.GetString() : null,
				periodType = periodObj.TryGetProperty("periodType", out JsonElement pt) ? pt.GetString() : null
			});
		}
	}
}
```