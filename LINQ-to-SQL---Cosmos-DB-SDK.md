LINQ to SQL / Cosmos DB SDK


* Cosmos  SQL 取得資料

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