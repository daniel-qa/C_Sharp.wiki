* **schema-less 的真正含義層次**

| 說法 | 意思 |
|------|------|
| schema-less | DB 不預先強制欄位結構 |
| schema-flexible | 每筆資料可以有不同結構 |
| schema-on-read | schema 在讀取時由應用程式解釋，而非寫入時強制 |

***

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

所以：

schema-less

真正意思是：

**「資料庫不預先強制欄位結構」**

不是：

完全沒有 schema

這點很重要。

因為實際上：

**每筆 JSON 還是有自己的 schema：**

```
{
  "name": "Tom",
  "age": 18
}
```

只是：

**schema 由資料本身決定**

**不是 DB 強制定義。**

所以很多人會更精準說：

**schema-flexible**

**而不是 truly schema-less。**