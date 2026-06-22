
* **標準的 ASP.NET Core Web API Controller Action**

```
     public async Task<IActionResult> AIMarkingGradeQuestion(JsonNode requestBody)
```

* **ex**

**API 定義層 / API 封裝 (API Wrapper)**

js 定義

```
    // AI 批閱結果查詢
    aiMarkingGetGradeQuestion: function (data) {
        return post('/test/aimarking-get-grade-question', data)
    }
```

**使用 HTTP POST 的方式來傳遞參數**

```
        // AI Marking (AI 批閱) - 主觀題（正式）
        [ProducesDefaultResponseType]
        [HttpPost("aimarking-grade-question")]
#if !DEBUG
        [Authorize(Roles = "IES")]
        [AuthToken(Roles = "teacher,admin")]
#endif
        public async Task<IActionResult> AIMarkingGradeQuestion(JsonNode requestBody)
        {
            // 取得輸入參數
            string message = requestBody?["message"]?.GetValue<string>();

            if (string.IsNullOrWhiteSpace(message))
            {
                return BadRequest(new { status = 400, msg = "message is required" });
            }
```
