<div align="center">

[![English](https://img.shields.io/badge/Language-English-blue.svg)](README.md)
[![中文](https://img.shields.io/badge/语言-中文-red.svg)](README_ZH.md)
[![日本語](https://img.shields.io/badge/言語-日本語-green.svg)](README_JA.md)
[![Deutsch](https://img.shields.io/badge/Sprache-Deutsch-orange.svg)](README_DE.md)
[![한국어](https://img.shields.io/badge/언어-한국어-yellow.svg)](README_KO.md)
[![Español](https://img.shields.io/badge/Idioma-Español-teal.svg)](README_ES.md)
[![Français](https://img.shields.io/badge/Langue-Français-purple.svg)](README_FR.md)
[![Português](https://img.shields.io/badge/Idioma-Português-pink.svg)](README_PT.md)

**Choose your language / 选择语言 / 言語を選択 / Sprache wählen / 언어 선택 / Elige tu idioma / Choisissez votre langue / Escolha seu idioma**

</div>

---

# MCP API - Sora2视频去水印服务

## 🎯 产品介绍

MCP API 是一个基于 Model Context Protocol (MCP) 的 Sora2 视频去水印服务，让您能够将 Sora2 视频去水印功能无缝集成到 Claude Desktop、OpenAI、Cursor、Dify、n8n 等主流 MCP 兼容工具的工作流中。通过简单的 API 密钥认证，几分钟内即可开始使用。

🌐 **官方文档页面**：[https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 快速开始

### 第一步：获取 API 密钥

1. 访问 [MCP API 页面](https://sora.thirdme.com/mcp)
2. 输入您的邮箱地址
3. 点击"生成API密钥"按钮
4. 复制生成的 API 密钥（请妥善保管，它将关联到您的订阅和使用配额）

> ⚠️ **重要提示**：请妥善保管您的 API 密钥。生成新密钥将替换您现有的密钥，如果重新生成，请更新您的 MCP 配置。

### 第二步：配置 Claude Desktop

将以下配置添加到您的 Claude Desktop 配置文件 `mcp.json` 中：

**配置文件位置：**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**配置内容：**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> 将 `YOUR_API_KEY` 替换为您在第一步中获取的实际 API 密钥。

### 第三步：在 Claude 中使用

配置完成后，重启 Claude Desktop，然后您就可以直接要求 Claude 去除 Sora2 视频的水印了：

**示例对话：**

```
请帮我去除这个Sora2视频的水印：https://sora.chatgpt.com/share/xxx
```

Claude 会自动调用 MCP API 处理视频并返回无水印视频的下载链接。

## ✨ 核心功能

### 🤖 AI智能去水印
- **智能检测**：AI 自动识别并移除 Sora2 视频中的水印
- **保持原画质**：去除水印的同时保持视频原始质量
- **快速处理**：5秒内完成处理，返回无水印视频链接

### 🔧 快速集成
- **简单配置**：只需添加配置文件和 API 密钥
- **广泛兼容**：支持所有 MCP 兼容工具（Claude Desktop、OpenAI、Cursor、Dify、n8n 等）
- **即插即用**：配置完成后立即可用，无需额外开发

### 🔒 安全可靠
- **UUID 认证**：基于 UUID 的身份认证机制
- **速率限制**：防止滥用，保障服务稳定
- **使用跟踪**：实时跟踪 API 使用情况和配额

### 📊 共享订阅
- **统一配额**：API 访问和网页版共享同一订阅配额
- **灵活使用**：可以在多个平台和工具中使用相同的订阅服务

## 📖 API 参考

### 端点

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### 可用工具

#### remove_watermark

移除 Sora2 视频的水印并获取无水印下载链接。支持 OpenAI Sora 视频 URL。

**输入参数：**
- `videoUrl` (string): 需要处理的 Sora2 视频 URL

**输出：**
返回包含以下信息的 JSON 对象：
- `videoUrl`: 无水印视频下载链接
- `thumbnailUrl`: 视频缩略图链接
- `videoInfo`: 视频详细信息

**示例：**

```json
{
  "videoUrl": "https://example.com/video.mp4",
  "thumbnailUrl": "https://example.com/thumbnail.jpg",
  "videoInfo": {
    "title": "Video Title",
    "duration": 30,
    "resolution": "1920x1080"
  }
}
```

### 错误代码

| 错误代码 | 说明 |
|---------|------|
| -32001 | 用户未找到 |
| -32003 | 需要订阅或使用限制已达上限 |
| -32004 | 处理视频失败 |

## 🛠️ 支持的平台

- ✅ Claude Desktop
- ✅ OpenAI (MCP 兼容)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ 其他 MCP 兼容工具

## 💡 使用场景

### 场景1：批量处理Sora2视频
在 Claude Desktop 中，您可以一次性处理多个 Sora2 视频：

```
请帮我处理以下Sora2视频并去除水印：
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### 场景2：集成到自动化工作流
在 n8n 或 Dify 中，可以将去水印功能集成到您的自动化工作流中，实现批量处理和自动化操作。

### 场景3：Cursor 开发助手
在 Cursor 中开发项目时，可以直接让 AI 助手处理 Sora2 视频的去水印任务，无需离开开发环境。

## 📝 注意事项

1. **API 密钥安全**：请妥善保管您的 API 密钥，不要将其分享给他人或提交到公共代码库
2. **配额限制**：API 使用受订阅配额限制，请合理使用
3. **视频格式**：目前仅支持 Sora2 视频 URL（sora.chatgpt.com/share/xxx 格式）
4. **处理时间**：大多数视频在 5 秒内完成处理
5. **数据安全**：处理后的视频会在 24 小时后自动从服务器删除

## ❓ 常见问题

### Q: API 密钥在哪里获取？
A: 访问 [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)，输入邮箱地址即可生成 API 密钥。

### Q: 如何测试 API 密钥是否有效？
A: 在 MCP API 页面生成密钥后，可以使用页面上的"测试API密钥"功能验证密钥有效性。

### Q: API 使用是否收费？
A: API 使用与网页版共享同一订阅配额，具体价格请参考 [定价页面](https://sora.thirdme.com/#pricing)。

### Q: 是否支持其他视频平台？
A: 目前主要支持 Sora2 视频（sora.chatgpt.com），未来可能会支持更多平台。

### Q: 如何处理订阅和配额问题？
A: API 访问使用与网页版相同的订阅服务，您可以在网页版管理订阅和查看使用情况。

## 📧 支持与反馈

如果您在使用过程中遇到任何问题或有任何建议，欢迎联系我们：

- 📧 邮箱：support@thirdme.com
- 🌐 官网：[https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 API 文档：[https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 许可证

本服务遵循 Sora Watermark Remover 的服务条款和隐私政策。

---

**🎉 开始使用 MCP API，让 AI 工作流更加强大！**

