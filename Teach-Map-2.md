
* **.NET Skill Tree**

## [1. 語言基礎](https://github.com/daniel-qa/C_Sharp/wiki/1.-%E8%AA%9E%E8%A8%80%E5%9F%BA%E7%A4%8E)

## 2. 物件導向 OOP

```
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
```
    
## 3. 類別設計相關

 * [繼承擴展](https://github.com/daniel-qa/C_Sharp/wiki/%E7%B9%BC%E6%89%BF%E6%93%B4%E5%B1%95)

## **4 . 資料操作與集合處理**

  * [陣列與 List](https://github.com/daniel-qa/C_Sharp/wiki/%E9%99%A3%E5%88%97%E8%88%87-List)
 
  * [LINQ](https://github.com/daniel-qa/C_Sharp/wiki/LINQ-%E7%94%A8%E6%B3%95)

## 5. 異步與多執行緒

```
    ├─ async / await
    ├─ Task / Task<T>
    ├─ Thread / ThreadPool / Parallel
    └─ CancellationToken
```

## 6. 例外與錯誤處理

```
    ├─ try / catch / finally
    ├─ throw / throw new
    └─ 自訂 Exception 
```

## 7. 檔案與資料序列化

 * [JSON: System.Text.Json / Newtonsoft.Json](https://github.com/daniel-qa/C_Sharp/wiki/JSON:-System.Text.Json---Newtonsoft.Json)

## 8 . 網路與 API
    
  * [REST API](https://github.com/daniel-qa/C_Sharp/wiki/REST-API)
    

## 9 .資料庫與持久化

* [Cosmos DB 實戰：LINQ 查詢與平行處理優化](https://github.com/daniel-qa/C_Sharp/wiki/Cosmos-DB-%E5%AF%A6%E6%88%B0%EF%BC%9ALINQ-%E6%9F%A5%E8%A9%A2%E8%88%87%E5%B9%B3%E8%A1%8C%E8%99%95%E7%90%86%E5%84%AA%E5%8C%96)


### ORM / DB Access

```
ADO.NET
Entity Framework Core
Dapper
LINQ to SQL
```
### Cosmos DB（拆兩層）

* * 基礎操作層

```
SDK CRUD
Document model
LINQ query
```
* * 架構設計層 ⭐（關鍵）

```
Partition Key
RU cost model
Consistency level
Indexing policy
Change Feed
Query pattern design
```
***

### Cosmos DB

* [Schema-less](https://github.com/daniel-qa/C_Sharp/wiki/Schema%E2%80%90less)

```
    ├─ ADO.NET
    ├─ Entity Framework Core
    ├─ Dapper
    └─ LINQ to SQL / Cosmos DB SDK
    └─ Cosmos DB
        ├─ Cosmos DB SDK
        ├─ Partition Key
        ├─ RU
        ├─ Consistency Level
        ├─ Automatic Indexing
        └─ LINQ to Cosmos DB
```


## 10. 設計模式與架構

 * [MVC / MVVM / Clean Architecture](https://github.com/daniel-qa/C_Sharp/wiki/MVC---MVVM---Clean-Architecture)


  * [LINQ to SQL,Cosmos DB SDK](https://github.com/daniel-qa/C_Sharp/wiki/LINQ-to-SQL---Cosmos-DB-SDK)

## 11. 工具與測試

```
    ├─ Logging: ILogger / Serilog / NLog
    ├─ 單元測試: xUnit / NUnit / MSTest
    ├─ 反射 Reflection
    └─ Attribute / Annotation
```