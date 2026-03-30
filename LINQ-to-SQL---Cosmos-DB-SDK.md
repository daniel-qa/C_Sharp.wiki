

* **Cosmos DB 取得資料**

```
///取得效期中的配額授權
List<string> schIds = new();

await foreach (var item in client
.GetContainer(Constant.TEAMModelOS, Constant.School)
.GetItemQueryIteratorSql<string>(
	queryText: $@"
		SELECT VALUE c.code 
		FROM c 
		WHERE c.dataType = 'servicePeriod' 
		  AND ARRAY_CONTAINS({JsonSerializer.Serialize(quotaProdCodeList)}, c.prodCode)
		  AND c.startDate <= {now} 
		  AND {now} <= c.endDate
	",
	requestOptions: null
))
		{
	schIds.Add(item.Replace("Product-", ""));
}
```

**client.GetContainer(...).GetItemQueryIteratorSql<string>(...)**

→ 從 Cosmos DB 取得指定 Database (TEAMModelOS) 和 Container (School) 裡的資料。

**GetItemQueryIteratorSql<string>(queryText)**

→ 使用 SQL 語法查詢 document，並回傳可異步迭代的結果。

**await foreach**

→ 逐筆取得查詢結果（非同步操作，避免阻塞）。