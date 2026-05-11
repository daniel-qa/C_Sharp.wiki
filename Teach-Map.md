C# 技術分類心智圖


```
1. 語言基礎
    ├─ 型別系統
    │   ├─ 值型別: int, double, bool, struct
    │   └─ 參考型別: class, interface, string, object
    ├─ 變數與常數
    ├─ 控制流程
    │   ├─ 條件判斷: if, switch
    │   ├─ 迴圈: for, foreach, while, do-while
    │   └─ 跳轉: break, continue, return, goto
    └─ 運算子
        ├─ 算術、比較、邏輯
        ├─ 位元運算
        └─ null-coalescing (??) 等

2. 物件導向 OOP
    ├─ 類別與物件: class, struct, record
    ├─ 封裝
    │   ├─ 屬性 Properties
    │   └─ 方法 Methods
    ├─ 繼承與多型
    │   ├─ Inheritance
    │   ├─ virtual / override / abstract
    │   └─ interface
    ├─ 建構子與析構子: constructor / destructor
    └─ 事件與委派
        ├─ delegate
        ├─ event
        └─ Lambda expressions (=>)

3. 類別設計相關
    ├─ 屬性設計
    ├─ 方法設計
    ├─ 繼承擴展
    └─ 擴充類別 (Extension / Decorator)

4. 資料操作與集合處理
    ├─ 陣列與 List
    ├─ Dictionary / HashSet / Queue / Stack
    ├─ IEnumerable / IEnumerator
    ├─ LINQ
    │   ├─ LINQ to Objects
    │   ├─ LINQ to SQL / EF Core
    │   ├─ LINQ to Cosmos DB
    │   └─ 常用操作: Select, Where, OrderBy, GroupBy, Join
    └─ 泛型 Generic Collection: List<T>, Dictionary<TKey,TValue>

5. 異步與多執行緒
    ├─ async / await
    ├─ Task / Task<T>
    ├─ Thread / ThreadPool / Parallel
    └─ CancellationToken

6. 例外與錯誤處理
    ├─ try / catch / finally
    ├─ throw / throw new
    └─ 自訂 Exception

7. 檔案與資料序列化
    ├─ System.IO: File, Directory, Stream
    ├─ JSON: System.Text.Json / Newtonsoft.Json
    ├─ XML: LINQ to XML
    └─ CSV / 其他格式

8. 網路與 API
    ├─ HttpClient
    ├─ REST API
    ├─ SignalR
    └─ gRPC

9. 資料庫與持久化
    ├─ ADO.NET
    ├─ Entity Framework Core
    ├─ Dapper
    └─ LINQ to SQL / Cosmos DB SDK
    └─ Cosmos DB
        ├─ Cosmos DB SDK
        ├─ [Schema-less](https://github.com/daniel-qa/C_Sharp/wiki/Schema%E2%80%90less)
        ├─ Partition Key
        ├─ RU
        ├─ Consistency Level
        ├─ Automatic Indexing
        └─ LINQ to Cosmos DB

10. 設計模式與架構
    ├─ Singleton / Factory / Repository
    ├─ Dependency Injection
    ├─ MVC / MVVM / Clean Architecture
    └─ SOLID 原則

11. 工具與測試
    ├─ Logging: ILogger / Serilog / NLog
    ├─ 單元測試: xUnit / NUnit / MSTest
    ├─ 反射 Reflection
    └─ Attribute / Annotation
```
