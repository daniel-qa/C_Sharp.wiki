
* **.NET Skill Tree**

## 1. 語言基礎

### 型別系統

* * **值型別: int, double, bool, struct**

* * [**參考型別: class, interface, string, object**](https://github.com/daniel-qa/C_Sharp/wiki/%E5%8F%83%E8%80%83%E5%9E%8B%E5%88%A5:-class,-interface,-string,-object)

### 變數與常數
* * **控制流程**
* * * **條件判斷: if, switch**

* * * * **迴圈: for, foreach, while, do-while**

* * * * **跳轉: break, continue, return, goto**

### 運算子

* * **算術、比較、邏輯**

* * * **位元運算**

* * **null-coalescing (??) 等**


## 2. 物件導向 OOP


### 類別與物件: class, struct, record

### 封裝

* * **屬性 Properties**

* * **方法 Methods**

### 繼承與多型

* * **Inheritance**

* * **virtual / override / abstract**

* * **interface**

### 建構子與析構子: constructor / destructor

### 事件與委派

* * **delegate**

* * **event**

* * **Lambda expressions (=>)**

    
## 3. 類別設計相關

 * [繼承擴展](https://github.com/daniel-qa/C_Sharp/wiki/%E7%B9%BC%E6%89%BF%E6%93%B4%E5%B1%95)

## 4 . 資料操作與集合處理

  * [陣列與 List](https://github.com/daniel-qa/C_Sharp/wiki/%E9%99%A3%E5%88%97%E8%88%87-List)
 
  * [LINQ](https://github.com/daniel-qa/C_Sharp/wiki/LINQ-%E7%94%A8%E6%B3%95)

## 5. 異步與多執行緒

### async / await

* * **Task / Task<T>**

* * **Thread / ThreadPool / Parallel**

* * **CancellationToken**

## 6. 例外與錯誤處理

### try / catch / finally

### throw / throw new

### 自訂 Exception 

## 7. 檔案與資料序列化

 * [JSON: System.Text.Json / Newtonsoft.Json](https://github.com/daniel-qa/C_Sharp/wiki/JSON:-System.Text.Json---Newtonsoft.Json)

## 8 . 網路與 API
    
  * [REST API](https://github.com/daniel-qa/C_Sharp/wiki/REST-API)


### ASP.NET Core Web API (Server 端接收)

* * **Controller & Routing (Attribute Routing)**

* * **Dependency Injection (服務注入)**
* * **Middleware (中間件)**

* * * **Exception Handling (全域錯誤處理)**

* * * **CORS (跨域處理)**

* * **Model Binding & Validation**

* * **Swagger / OpenAPI (與前端對接的契約)**

### HTTP 用戶端 (Client 端發送) ⭐ [PostAsJsonAsync 歸類在此]

* * **HttpClient & IHttpClientFactory**

* * **JSON 整合擴充方法 (PostAsJsonAsync, GetFromJsonAsync)**
	
	
### REST API 設計規範	

### HTTP Methods & Status Codes

### DTO (Data Transfer Object) 設計

```
8. 網路與 API (優化版)
    ├─ ASP.NET Core Web API
    │  ├─ Controller & Routing (Attribute Routing)
    │  ├─ Dependency Injection (服務注入) ⭐
    │  ├─ Middleware (中間件)
    │  │  ├─ Exception Handling (全域錯誤處理)
    │  │  └─ CORS (跨域處理)
    │  ├─ Model Binding & Validation
    │  └─ Swagger / OpenAPI (與前端對接的契約)
    └─ REST API 設計規範
    ├─ HTTP Methods & Status Codes
    └─ DTO (Data Transfer Object) 設計
```    

## 9 .資料庫與持久化

### Relational DB

* * **SQL Server**

* * **EF Core**

* * **Dapper**

### NoSQL / Cloud Data Store

  * * **基礎概念層**

  * * * **CAP 定理 (Consistency, Availability, Partition Tolerance) ⭐ 理論核心**

  * * * [**Schema-less**](https://github.com/daniel-qa/C_Sharp/wiki/Schema%E2%80%90less)

  * * * Document model

  * * * Key-Value model

  * * * JSON data structure

  * * * SDK CRUD

  * * * LINQ query

  * * **Cosmos DB（基礎操作層）**
  
  * * * Cosmos DB SDK

  * * * Container / Item 操作

  * * * LINQ to Cosmos DB

  * * * Query API（SQL-like query）

 * * * [**Cosmos DB 實戰：LINQ 查詢與平行處理優化**](https://github.com/daniel-qa/C_Sharp/wiki/Cosmos-DB-%E5%AF%A6%E6%88%B0%EF%BC%9ALINQ-%E6%9F%A5%E8%A9%A2%E8%88%87%E5%B9%B3%E8%A1%8C%E8%99%95%E7%90%86%E5%84%AA%E5%8C%96)

* * * [**Query API（SQL-like query）**](https://github.com/daniel-qa/C_Sharp/wiki/Query-API%EF%BC%88SQL%E2%80%90like-query%EF%BC%89) ⭐

```
	SELECT / WHERE
	ORDER BY
	OFFSET LIMIT
	ARRAY_CONTAINS
	JOIN
	Aggregate Functions
```


  * * **架構設計層（Distributed Data Design ⭐）**
  * * * Partition Key（核心設計）
  * * * RU cost model（成本控制）
  * * * Consistency level（一致性模型）
  * * * Indexing policy（索引策略）
  * * * Change Feed（事件流）
  * * * Query pattern design（查詢模式設計）

## 10. 設計模式與架構

### [MVC / MVVM / Clean Architecture](https://github.com/daniel-qa/C_Sharp/wiki/MVC---MVVM---Clean-Architecture)


### [LINQ to SQL,Cosmos DB SDK](https://github.com/daniel-qa/C_Sharp/wiki/LINQ-to-SQL---Cosmos-DB-SDK)

## 11. 工具與測試

### Logging: ILogger / Serilog / NLog

### 單元測試: xUnit / NUnit / MSTest

### 反射 Reflection

### Attribute / Annotation
