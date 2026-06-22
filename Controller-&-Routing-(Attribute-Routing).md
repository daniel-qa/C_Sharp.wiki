
* **標準的 ASP.NET Core Web API Controller Action**

```
     public async Task<IActionResult> AIMarkingGradeQuestion(JsonNode requestBody)
```

* ex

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
