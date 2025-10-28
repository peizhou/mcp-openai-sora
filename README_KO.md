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

# MCP API - Sora2 비디오 워터마크 제거 서비스

## 🎯 제품 소개

MCP API는 Model Context Protocol (MCP) 기반의 Sora2 비디오 워터마크 제거 서비스로, Claude Desktop, OpenAI, Cursor, Dify, n8n 등 주요 MCP 호환 도구의 워크플로우에 Sora2 비디오 워터마크 제거 기능을 원활하게 통합할 수 있습니다. 간단한 API 키 인증으로 몇 분 안에 시작할 수 있습니다.

🌐 **공식 문서 페이지**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 빠른 시작

### 1단계: API 키 받기

1. [MCP API 페이지](https://sora.thirdme.com/mcp) 방문
2. 이메일 주소 입력
3. "API 키 생성" 버튼 클릭
4. 생성된 API 키 복사 (안전하게 보관하세요. 구독 및 사용 할당량과 연결됩니다)

> ⚠️ **중요**: API 키를 안전하게 보관하세요. 새 키를 생성하면 기존 키가 교체됩니다. 재생성하는 경우 MCP 설정을 업데이트하세요.

### 2단계: Claude Desktop 설정

Claude Desktop 설정 파일 `mcp.json`에 다음 구성을 추가합니다:

**설정 파일 위치:**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**구성:**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> `YOUR_API_KEY`를 1단계에서 받은 실제 API 키로 교체하세요.

### 3단계: Claude에서 사용하기

설정 후 Claude Desktop을 다시 시작하면 Claude에 직접 Sora2 비디오의 워터마크 제거를 요청할 수 있습니다:

**사용 예:**

```
이 Sora2 비디오에서 워터마크를 제거해 주세요: https://sora.chatgpt.com/share/xxx
```

Claude는 자동으로 MCP API를 호출하여 비디오를 처리하고 워터마크 없는 비디오 다운로드 링크를 반환합니다.

## ✨ 주요 기능

### 🤖 AI 기반 워터마크 제거
- **지능형 감지**: AI가 자동으로 Sora2 비디오의 워터마크를 감지 및 제거
- **품질 유지**: 워터마크를 제거하면서 원본 비디오 품질 유지
- **빠른 처리**: 5초 이내에 처리 완료, 워터마크 없는 비디오 링크 반환

### 🔧 빠른 통합
- **간단한 설정**: 설정 파일과 API 키만 추가하면 완료
- **광범위한 호환성**: 모든 MCP 호환 도구(Claude Desktop, OpenAI, Cursor, Dify, n8n 등) 지원
- **즉시 사용 가능**: 설정 후 즉시 사용 가능, 추가 개발 불필요

### 🔒 안전하고 신뢰할 수 있음
- **UUID 인증**: UUID 기반 인증 메커니즘
- **속도 제한**: 남용 방지 및 서비스 안정성 보장
- **사용 추적**: API 사용량 및 할당량 실시간 추적

### 📊 공유 구독
- **통합 할당량**: API 액세스와 웹 버전이 동일한 구독 할당량 공유
- **유연한 사용**: 여러 플랫폼과 도구에서 동일한 구독 서비스 사용 가능

## 📖 API 참조

### 엔드포인트

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### 사용 가능한 도구

#### remove_watermark

Sora2 비디오에서 워터마크를 제거하고 깨끗한 다운로드 링크를 가져옵니다. OpenAI Sora 비디오 URL을 지원합니다.

**입력 매개변수:**
- `videoUrl` (string): 처리할 Sora2 비디오 URL

**출력:**
다음 정보를 포함하는 JSON 개체 반환:
- `videoUrl`: 워터마크 없는 비디오 다운로드 링크
- `thumbnailUrl`: 비디오 썸네일 링크
- `videoInfo`: 상세 비디오 정보

**예:**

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

### 오류 코드

| 오류 코드 | 설명 |
|---------|------|
| -32001 | 사용자를 찾을 수 없음 |
| -32003 | 구독이 필요하거나 사용 제한에 도달함 |
| -32004 | 비디오 처리 실패 |

## 🛠️ 지원 플랫폼

- ✅ Claude Desktop
- ✅ OpenAI (MCP 호환)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ 기타 MCP 호환 도구

## 💡 사용 사례

### 사용 사례 1: Sora2 비디오 일괄 처리
Claude Desktop에서 여러 Sora2 비디오를 한 번에 처리할 수 있습니다:

```
다음 Sora2 비디오를 처리하고 워터마크를 제거해 주세요:
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### 사용 사례 2: 자동화 워크플로우에 통합
n8n 또는 Dify에서 워터마크 제거 기능을 자동화 워크플로우에 통합하여 일괄 처리 및 자동화 작업을 수행할 수 있습니다.

### 사용 사례 3: Cursor 개발 도우미
Cursor에서 프로젝트를 개발할 때 개발 환경을 벗어나지 않고 AI 도우미에 직접 Sora2 비디오 워터마크 제거 작업을 요청할 수 있습니다.

## 📝 주의사항

1. **API 키 보안**: API 키를 안전하게 보관하고 다른 사람과 공유하거나 공개 저장소에 커밋하지 마세요
2. **할당량 제한**: API 사용은 구독 할당량 제한을 받습니다. 책임감 있게 사용하세요
3. **비디오 형식**: 현재는 Sora2 비디오 URL(sora.chatgpt.com/share/xxx 형식)만 지원합니다
4. **처리 시간**: 대부분의 비디오는 5초 이내에 처리됩니다
5. **데이터 보안**: 처리된 비디오는 24시간 후 서버에서 자동으로 삭제됩니다

## ❓ 자주 묻는 질문

### Q: API 키는 어디서 받을 수 있나요?
A: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)를 방문하여 이메일 주소를 입력하면 API 키를 생성할 수 있습니다.

### Q: API 키가 유효한지 테스트하는 방법은 무엇인가요?
A: MCP API 페이지에서 키를 생성한 후, 페이지의 "API 키 테스트" 기능을 사용하여 키의 유효성을 확인할 수 있습니다.

### Q: API 사용은 요금이 부과되나요?
A: API 사용은 웹 버전과 동일한 구독 할당량을 공유합니다. 구체적인 가격은 [가격 페이지](https://sora.thirdme.com/#pricing)를 참조하세요.

### Q: 다른 비디오 플랫폼을 지원하나요?
A: 현재는 주로 Sora2 비디오(sora.chatgpt.com)를 지원합니다. 향후 더 많은 플랫폼이 지원될 수 있습니다.

### Q: 구독 및 할당량 문제는 어떻게 처리하나요?
A: API 액세스는 웹 버전과 동일한 구독 서비스를 사용합니다. 웹 버전에서 구독을 관리하고 사용량을 확인할 수 있습니다.

## 📧 지원 및 피드백

사용 중 문제가 발생하거나 제안사항이 있으시면 언제든지 문의하세요:

- 📧 이메일: support@thirdme.com
- 🌐 웹사이트: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 API 문서: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 라이선스

이 서비스는 Sora Watermark Remover의 서비스 약관 및 개인정보 보호정책을 따릅니다.

---

**🎉 MCP API를 사용하여 AI 워크플로우를 더욱 강력하게 만들어보세요!**

