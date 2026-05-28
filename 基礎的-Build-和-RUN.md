兩種方式執行：

方法一：dotnet run（最簡單）

執行 HelloWorld（根目錄）：

powershell

```
dotnet run --project c:\Code\HelloWorld.csproj
```
執行 HelloWorldApp（子目錄）：

powershell

```
dotnet run --project c:\Code\HelloWorldApp\HelloWorldApp.csproj
```
方法二：直接執行編譯好的 exe

先 build：

powershell

```
dotnet build c:\Code\HelloWorld.csproj
```
再執行輸出的 .exe，通常在 bin\Debug\net8.0\ 下。

