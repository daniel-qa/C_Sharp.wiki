* 執行檔形式

* 配合 Jenkins 

***

* [函式](https://github.com/daniel-qa/C_Sharp/wiki/%E5%87%BD%E5%BC%8F)


```
dotnet new console --framework net8.0 --use-program-main
```

```
dotnet run
```

* 格式
```
namespace my_project
{
    using System;
    using System.IO;

    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello, World!");
        }
    }
}
```

* 查詢指定目錄的磁碟空間大小

```
namespace my_project
{
    using System;
    using System.IO;

    class Program
    {
    static void Main()
        {
            string directoryPath = @"D:\Code\C_Sharp\my_project"; // 替換成你想要查詢的目錄路徑

            DriveInfo drive = new DriveInfo(Path.GetPathRoot(directoryPath));
            long availableSpaceInBytes = drive.AvailableFreeSpace;
            long availableSpaceInMB = availableSpaceInBytes / (1024 * 1024); // 轉換成MB

            if (availableSpaceInMB < 100)
            {
                Console.WriteLine("磁碟空間不足，請釋放空間或移動檔案。");
            }
            else
            {
                Console.WriteLine("磁碟空間足夠。");
            }
        }
    }

}

```