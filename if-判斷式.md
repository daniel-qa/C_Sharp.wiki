# if 判斷式


* boolean 

```
 if(false)
 {
   // do something
 }
```

* 大小判斷

```
int x = 10;

if (x > 5)
{
    Console.WriteLine("x 大於 5");
}
else
{
    Console.WriteLine("x 不大於 5");
}

```

* 邏輯運算符的使用

在 if 判斷式中，可以使用邏輯運算符來組合多個條件：

&&：邏輯與，兩個條件都必須為真。
||：邏輯或，其中一個條件為真即可。
!：邏輯非，將布林值反轉。

```
int a = 5, b = 10;

if (a > 0 && b > 0)
{
    Console.WriteLine("a 和 b 都大於 0");
}

if (a == 5 || b == 5)
{
    Console.WriteLine("a 或 b 等於 5");
}

if (!(a == 0))
{
    Console.WriteLine("a 不等於 0");
}

```

* else if

```
int score = 85;

if (score >= 90)
{
    Console.WriteLine("成績等級：A");
}
else if (score >= 80)
{
    Console.WriteLine("成績等級：B");
}
```