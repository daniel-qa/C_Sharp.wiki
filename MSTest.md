# MSTest


* [C#单元测试，MsTest的基本使用](https://github.com/daniel-qa/C_Sharp/wiki/C%23%E5%96%AE%E5%85%83%E6%B8%AC%E8%A9%A6%EF%BC%8CMsTest%E7%9A%84%E5%9F%BA%E6%9C%AC%E4%BD%BF%E7%94%A8)

***

[#](https://littlehorseboy.github.io/2020/03/01/2020-csharp-VisualStudio-MSTest/#%E6%96%B0%E5%BB%BA%E4%B8%BB%E6%8E%A7%E5%8F%B0%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F)


# 建立測試專案
接下來就是要寫測試的程式碼了，建立測試專案的起手式，有兩種

第一種，手動建立測試專案
對解決方案點右鍵來**新增專案**



搜尋 MSTest，**選擇 MSTest 測試專案**，並輸入專案名稱後按下建立


建立後會在右側方案總管對測試專案的相依性點右鍵，**將要測試專案加入參考，因為這兩個專案的 RootNamespace 是不一樣的，沒有加入參考會存取不到**