# CancellationToken

CancellationToken 是 .NET 提供的一種機制，用來協調多個任務和線程之間的取消操作。它在異步編程和並行處理中非常有用，尤其是當你需要能夠取消長時間運行的操作時。

## 主要概念

* CancellationTokenSource:

用來創建和控制 CancellationToken。它可以發出取消請求。

* CancellationToken:

提供了一個可以傳遞給任務或操作的標記，這些任務或操作會根據該標記來響應取消請求。

## 如何使用

* **創建 CancellationToken**

你首先需要創建一個 CancellationTokenSource，然後從中獲取 CancellationToken：

```
CancellationTokenSource cts = new CancellationTokenSource();
CancellationToken token = cts.Token;
```

* **傳遞 CancellationToken 給操作**

當你啟動一個可以取消的操作時，將 CancellationToken 傳遞給該操作：

```
HttpResponseMessage response = await client.PostAsync(strAPIUrl, content, token);
```

* **發出取消請求**

你可以**在需要取消操作時調用 CancellationTokenSource.Cancel 方法**：

```
cts.Cancel();
```

* **在操作中檢查 CancellationToken**

需要取消的操作**應該定期檢查 CancellationToken 的狀態，以響應取消請求**：

```
public async Task SomeCancelableOperation(CancellationToken token)
{
    for (int i = 0; i < 100; i++)
    {
        if (token.IsCancellationRequested)
        {
            // 清理資源
            token.ThrowIfCancellationRequested();
        }

        // 執行操作
        await Task.Delay(100); // 模擬一些工作
    }
}
```