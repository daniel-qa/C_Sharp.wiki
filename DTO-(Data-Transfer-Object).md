### 什麼是 DTO？

**DTO 的核心目的就是「打包資料」**。

**它像是一個快遞箱，把零散的資料組合在一起，方便在不同的系統、服務、或是前後端（例如 C# 後端與你的 Vue2 前端）之間進行傳送。**


這裡幫你寫一個最精簡、最標準的 DTO (Data Transfer Object) 範例，並對比它在 C# 後端與你的 Vue2 前端之間是如何傳遞與使用的：

### 1. C# 後端 (定義與回傳 DTO)

在後端，我們定義一個乾淨的 DTO 類別，並在 API 控制器中直接回傳它。

```
C#
using Microsoft.AspNetCore.Mvc;

namespace MyProject.Controllers
{
    // 1. 定義精簡的 DTO
    public class UserDto
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public string Email { get; set; }
    }

    // 2. 在 API 中使用
    [ApiController]
    [Route("api/[controller]")]
    public class UserController : ControllerBase
    {
        [HttpGet("{id}")]
        public ActionResult<UserDto> GetUser(int id)
        {
            // 模擬從資料庫撈出資料後，轉換成 DTO 包裝
            var user = new UserDto
            {
                Id = id,
                Name = "Alex",
                Email = "alex@example.com"
            };

            return Ok(user); // C# 會自動將其轉為 JSON: {"id": 1, "name": "Alex", "email": "alex@example.com"}
        }
    }
}
```
### 2. Vue2 前端 (接收並渲染 DTO)

前端透過 Axios 拿到這個 DTO（JSON 格式）後，直接對應到 Vue 的 data 傳遞給畫面。

```
程式碼片段
<template>
  <div class="user-card">
    <Card style="width:350px">
      <p slot="title">用戶資訊 (DTO)</p>
      <ul>
        <li><strong>ID:</strong> {{ userInfo.id }}</li>
        <li><strong>姓名:</strong> {{ userInfo.name }}</li>
        <li><strong>信箱:</strong> {{ userInfo.email }}</li>
      </ul>
    </Card>
  </div>
</template>

<script>
export default {
  data() {
    return {
      // 用來接收後端 DTO 的結構
      userInfo: {
        id: null,
        name: '',
        email: ''
      }
    };
  },
  created() {
    this.fetchUserData();
  },
  methods: {
    fetchUserData() {
      // 模擬呼叫 C# API
      this.$http.get('/api/user/1')
        .then(res => {
          // 後端回傳的 DTO 直接賦值給前端變數
          this.userInfo = res.data; 
        })
        .catch(err => {
          this.$Message.error('資料載入失敗');
        });
    }
  }
};
</script>
```
關鍵特點

**DTO 裡面只有欄位定義（Id, Name, Email），沒有存取資料庫的邏輯，也沒有任何 UI 邏輯。**

前後端橋樑： 後端怎麼定義，前端 JSON 就怎麼拿，這就是 DTO 最經典的精簡用法。