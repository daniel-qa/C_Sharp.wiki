**Cosmos DB 不要求固定資料結構（schema）**

也就是：

你不用像傳統 SQL Database 那樣：
```
先建 table
定義欄位
ALTER TABLE
migration
```
才能存資料。


## Cosmos DB（Document Database）

Cosmos DB 是存 JSON document：

```
{
  "id": "1",
  "name": "Tom"
}
```
下一筆可以：

```
{
  "id": "2",
  "name": "Mary",
  "isZhuyin": true
}
```

甚至：

```
{
  "id": "3",
  "title": "國文",
  "tags": ["注音", "教育"]
}
```

全部都合法。

因為：

**Cosmos DB 不強制 document 結構一致**