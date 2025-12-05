
Roslyn 本身是 C# 和 VB.NET 的編譯器平台，所以它是語言層級的東西，不是 ASP.NET 特有的。

C# / VB.NET → Roslyn 直接編譯這些語言，做語法檢查、型別檢查、生成 IL。

ASP.NET / ASP.NET Core → 只是使用 C# 作為程式語言的應用框架，所以你在 ASP.NET 裡寫的程式碼，底層仍然是 Roslyn 幫你編譯的。

