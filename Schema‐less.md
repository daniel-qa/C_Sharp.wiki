
直接在物件新增欄位，在寫入資料庫時，就可以新增資料欄位
```
 exerciseItem.isZhuyin = !!this.$refs.single.stemEditor.isZhuyinFont
```

***

* **schema-less 的真正含義層次**

| 說法 | 意思 |
|------|------|
| schema-less | DB 不預先強制欄位結構 |
| schema-flexible | 每筆資料可以有不同結構 |
| schema-on-read | schema 在讀取時由應用程式解釋，而非寫入時強制 |

這三個說法其實在描述同一件事的不同面向。

**實際影響**

**Cosmos DB 不管你的 document 長什麼樣，但你的 應用程式仍然需要處理 schema，只是責任從 DB 移到了 code 層：**

```
csharp// C# 端仍然要定義結構

public class UserDocument
{
    public string Name { get; set; }
    public int? Age { get; set; }  // nullable 因為不保證每筆都有
}
```

這帶來的取捨
好處：

```
不同版本的 document 可以共存，migration 壓力小
```
結構演進彈性大

壞處：

```
schema 的一致性責任落在開發者身上
舊資料缺欄位時要在 code 防禦性處理
沒有 DB 層的型別保護
```


所以你說的結論很對：schema-flexible 才是更誠實的說法，schema 不是消失了，只是換了存在的位置。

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