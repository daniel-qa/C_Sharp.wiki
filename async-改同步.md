# async 改同步

當你想要將異步方法轉換為同步方法時，可以使用 .Result 屬性來獲取異步操作的結果。

```
  string responString = await responB.Content.ReadAsStringAsync();
```

改同步

> 去 await, 結尾加入 .Result
```
   string responseString = responseB.Content.ReadAsStringAsync().Result;
```


p.s 需要注意的是，這樣的轉換可能會導致應用程序的性能問題或死鎖，特別是在 UI 線程上使用時。