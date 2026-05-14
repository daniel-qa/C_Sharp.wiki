Cosmos DB 查詢語法（SQL API）

* 查詢語法

```
SELECT * FROM c
WHERE c.code = 'Item-1595321354'
ORDER BY c.createTime DESC
```
* 語法說明

```
FROM c
c = container 中的每筆 document
```
每筆資料都是一個 JSON


* SELECT *
```
回傳完整 document（所有欄位）
```

* WHERE

```
c.code = 'Item-1595321354'
```
篩選符合條件的資料

* ORDER BY

```
ORDER BY c.createTime DESC
```
依時間排序

DESC = 新 → 舊

ASC = 舊 → 新



* Cosmos DB 重點

```
Schema-less（JSON 結構）
Partition Key 影響查詢效能
ORDER BY 需索引支援
SELECT * 成本較高（RU 較高）
```

* 常見用法

```
SELECT TOP 1 *
FROM c
WHERE c.code = @code
ORDER BY c.createTime DESC
```
👉 取最新一筆資料

* 一句話總結

**用 JSON 查資料 + 篩選 + 排序 + 回傳結果**