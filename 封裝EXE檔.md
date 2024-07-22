# 封裝EXE檔

## 針對比較低版本的程式

```
dotnet publish -c Release -r win-x64 --self-contained
```

p.s 在 .csproj 檔案的目錄，下 publish 指令


***

* 1. 编译项目：使用命令行工具进入项目目录，执行「**dotnet build**」命令进行编译。

* 2. 生成 EXE 文件：使用「**dotnet publish**」命令生成可执行文件，具体使用方法为「**dotnet publish -r win-x64 -c Release**」（以 Windows 64 位系统为例）。


```
把 Release 的檔案全部 COPY

或是獨立打包成單文件檔 EXE

```