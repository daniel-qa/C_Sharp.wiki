# 封裝EXE檔

**在專案資料夾(.csproj 檔的目錄下)，執行 publish 指令封裝**

```
dotnet publish -c Release -r win-x64 --self-contained
```


***

## 針對比較低版本的程式



```
dotnet publish -c Release -r win-x64 --self-contained
```

p.s **在 .csproj 檔案的目錄，下 publish 指令**



* .csproj 的設定參考

```
<Project Sdk="Microsoft.NET.Sdk.WindowsDesktop">

  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>netcoreapp3.1</TargetFramework>
    <UseWPF>true</UseWPF>
    <PublishSingleFile>true</PublishSingleFile>
    <RuntimeIdentifier>win-x64</RuntimeIdentifier>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
  </ItemGroup>

</Project>
```

主要是這兩項目

```
<PublishSingleFile>true</PublishSingleFile>
<RuntimeIdentifier>win-x64</RuntimeIdentifier>
```

***

* 1. 编译项目：使用命令行工具进入项目目录，执行「**dotnet build**」命令进行编译。

* 2. 生成 EXE 文件：使用「**dotnet publish**」命令生成可执行文件，具体使用方法为「**dotnet publish -r win-x64 -c Release**」（以 Windows 64 位系统为例）。


```
把 Release 的檔案全部 COPY

或是獨立打包成單文件檔 EXE

```