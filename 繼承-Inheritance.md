繼承 Inheritance

```
namespace TEAMModelOS.SDK.Models
{
    /// <summary>
    /// 擴展 Share，增加被分享教師資訊
    /// </summary>
    public class Share2 : Share
    {
        /// <summary> 被分享者的教師 ID（從 code 解析而來）</summary>
        public string sharedTeacherId { get; set; }

        /// <summary> 被分享者的教師姓名</summary>
        public string sharedTeacherName { get; set; }

        public Share2() : base() { }
    }
}

```