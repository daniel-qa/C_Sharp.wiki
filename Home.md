* **AI Coding 需要掌握的**

| 核心分類 | 關鍵 C# 特性 / 項目 | 核心目的與價值 |
|---|---|---|
| 基礎型別與結構 | `class` vs `struct`、`record class` / `record struct`、元組 (Tuples) 與捨棄變數 (`_`) | 掌握記憶體配置差異，並利用記錄與元組建立乾淨、不可變的資料模型。 |
| 型別安全與空值處理 | 可為 `null` 參考型別 (`?`、`!` 主動防禦)、模式比對 (Pattern Matching / `switch` 運算式) | 善用編譯期空值檢查減少崩潰，並以宣告式語法簡化複雜條件判斷。 |
| 記憶體與效能控制 | Stack vs Heap、`ref struct`、`Span<T>` / `ReadOnlySpan<T>`、`IDisposable` / `IAsyncDisposable` | 進行零記憶體配置（Zero-allocation）的高效能處理，並確保資源正確釋放。 |
| 非同步與資料流 | `Task` vs `ValueTask`、`async` / `await` 最佳實踐、LINQ 查詢與延遲執行 | 避免非同步死結與效能陷阱，並掌握高效操作資料集合的方法。 |


### C# Discard（_）

**_ 代表「捨棄這個回傳值，不建立變數」**。常用於不需要的 tuple 解構結果，避免 unused variable 警告。


```
// 只需要 blob_sas，uri 不用
var (_, blob_sas) = _azureStorage.GetBlobContainerSAS(tmid, BlobContainerSasPermissions.Read);
```
其他常見用法：
```
```
_ = SomeMethod();                    // 忽略回傳值
if (int.TryParse(s, out _)) { }      // 只要成功與否，不要解析結果
```
注意：_ 只有在「解構 / out 參數 / pattern matching」這類語境下才是 discard；若單獨寫 var _ = expr;，則是真的宣告一個叫 _ 的變數（例如用來觸發 await using 的 dispose），兩者不衝突，由語法位置決定。



## {} 的返回數值

* C# {} 插值语法只能返回字符串，不能直接嵌入复杂类型。

✅ JsonSerializer.Serialize(obj) 返回 JSON 字符串，而不是 JSON 数组。

如果 {} 内部的表达式是一个对象，它会**自动调用 ToString() 方法**。

✅ 要传递数组，应该用 WithParameter，而不是 JsonSerializer.Serialize。