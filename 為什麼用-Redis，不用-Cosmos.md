因為統計數字的查詢頻率遠高於試題的寫入頻率，所以用快取來加速。
如果不這樣做的問題

每次前端要顯示「這個學段有幾題、各科幾題」，就要掃一次 Cosmos：

```
sqlSELECT c.gradeIds, c.subjectId, c.periodId, c.type, c.level 
FROM c WHERE c.pid = null AND c.periodId = '...'
```
Cosmos 是按 RU（Request Unit）計費，全掃很貴，而且慢。

這樣做的好處

