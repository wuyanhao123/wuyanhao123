# 考试倒计时小工具

一个美观、实用的考试倒计时工具，帮助你追踪考试日期。

## 功能特性

- 🎨 **精美界面**：动态渐变背景，现代化卡片式设计
- ⏱️ **实时倒计时**：显示天、时、分、秒四维倒计时
- 📊 **进度显示**：可视化进度条展示已过去/剩余时间百分比
- ⚠️ **状态提醒**：根据剩余时间自动切换警告/危险状态
- 📱 **响应式设计**：完美适配桌面端和移动端

## 使用方法

1. **打开工具**：用浏览器打开 `index.html` 文件，或启动本地服务器访问
2. **输入考试信息**：
   - 考试名称（如：高考、期末考试）
   - 考试日期和时间
3. **开始倒计时**：点击"开始倒计时"按钮
4. **查看结果**：实时显示倒计时和进度

## 启动本地服务器

### PowerShell
```powershell
Add-Type -AssemblyName System.Web
$listener = New-Object System.Net.HttpListener
$listener.Prefixes.Add("http://localhost:8080/")
$listener.Start()
Write-Host "Server running on http://localhost:8080"
while ($listener.IsListening) {
    $context = $listener.GetContext()
    $request = $context.Request
    $response = $context.Response
    $localPath = $request.Url.LocalPath
    if ($localPath -eq "/") { $localPath = "/index.html" }
    $filePath = Join-Path (Get-Location) $localPath.TrimStart('/')
    if (Test-Path $filePath) {
        $content = [System.IO.File]::ReadAllBytes($filePath)
        $response.ContentLength64 = $content.Length
        $response.OutputStream.Write($content, 0, $content.Length)
    } else {
        $response.StatusCode = 404
    }
    $response.Close()
}
```

### Python
```bash
python -m http.server 8080 --bind 127.0.0.1
```

## 技术实现

- **前端技术**：HTML5 + CSS3 + JavaScript
- **样式特点**：CSS动画、渐变背景、毛玻璃效果
- **交互特点**：实时更新、状态切换、平滑过渡

## 文件结构

```
.
├── index.html    # 主页面文件
└── README.md     # 项目说明文档
```

## 状态颜色说明

| 状态 | 剩余时间比例 | 颜色 | 效果 |
|------|-------------|------|------|
| 正常 | > 30% | 紫色渐变 | 静态显示 |
| 警告 | 10% - 30% | 粉色渐变 | 慢速闪烁 |
| 危险 | < 10% | 红色渐变 | 快速闪烁 |

---

祝你考试顺利！🎓
