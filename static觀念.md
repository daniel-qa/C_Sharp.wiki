# static觀念

```
string device_id,channel_id,channel_pin;
static string device_id,channel_id,channel_pin;
```


## 主要區別：

```
*作用範圍（Scope）：

實例變數的作用範圍僅限於它們所屬的實例或物件。
靜態變數的作用範圍是整個類，可以被類的所有實例訪問。

*記憶體使用：

每個類的實例都有自己的實例變數，這些變數佔用額外的記憶體。
靜態變數在記憶體中只有一份，無論類的實例數量如何。

*使用方法：

實例變數通常用於保存與特定實例有關的狀態或數據。
靜態變數通常用於在整個類中保持共享的狀態或數據，或者用於實現全域訪問點或靜態工具類。
選擇使用的考量：

*使用實例變數：

當需要將狀態或數據與特定的類實例關聯時。
當需要避免多個實例之間的數據共享或衝突時。

*使用靜態變數：

當某些數據在整個類的所有實例之間共享時。
當需要在不創建類實例的情況下訪問某些數據時。
```

* 不實作，就使用 class 的變數

要加 static 

```
public static class SseRequestHeaders
{
    public static string XAuthNAME { get; set; } // 請填入產品名稱(ClientID Name)，必須填入
    public static string XAuthDID { get; set; } // 請填入裝置唯一碼(Device ID)，非必須僅HiTeach、HiTeachCC
    public static string XAuthCID { get; set; } // 請填入教室頻道號碼(Channel ID)，非必須僅HiTeach、HiTeachCC
    public static string XAuthPIN { get; set; } // 請填入教室PIN碼，非必須僅HiTeach、HiTeachCC
    public static string XAuthAPP { get; set; } // 請填入應用代號，議課功能(sok)、互動功能(irs)、非必須僅HiTeach、HiTeachCC
}
```
* 使用範例
```
        // 設定靜態類的靜態屬性來傳遞參數
        SseRequestHeaders.XAuthNAME = "填入產品名稱";
        SseRequestHeaders.XAuthDID = "填入裝置唯一碼";
        SseRequestHeaders.XAuthCID = "填入教室頻道號碼";
        SseRequestHeaders.XAuthPIN = "填入教室PIN碼";
        SseRequestHeaders.XAuthAPP = "填入應用代號";
```