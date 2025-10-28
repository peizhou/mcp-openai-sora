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

# MCP API - Sora2動画透かし除去サービス

## 🎯 製品紹介

MCP API は Model Context Protocol (MCP) に基づく Sora2 動画透かし除去サービスで、Claude Desktop、OpenAI、Cursor、Dify、n8n などの主流 MCP 互換ツールのワークフローに Sora2 動画透かし除去機能をシームレスに統合できます。シンプルな API キー認証で数分以内に始められます。

🌐 **公式ドキュメントページ**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 クイックスタート

### ステップ1: APIキーを取得する

1. [MCP API ページ](https://sora.thirdme.com/mcp) にアクセス
2. メールアドレスを入力
3. 「APIキーを生成」ボタンをクリック
4. 生成された API キーをコピー（安全に保管してください。サブスクリプションと使用クォータに関連付けられています）

> ⚠️ **重要**: API キーを安全に保管してください。新しいキーを生成すると、既存のキーが置き換えられます。再生成する場合は、MCP 設定を更新してください。

### ステップ2: Claude Desktop を設定する

Claude Desktop の設定ファイル `mcp.json` に以下の設定を追加します：

**設定ファイルの場所：**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**設定内容：**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> `YOUR_API_KEY` をステップ1で取得した実際の API キーに置き換えてください。

### ステップ3: Claude で使用する

設定後、Claude Desktop を再起動すると、Claude に直接 Sora2 動画の透かし除去を依頼できます：

**使用例：**

```
このSora2動画から透かしを除去してください：https://sora.chatgpt.com/share/xxx
```

Claude は自動的に MCP API を呼び出して動画を処理し、透かしなし動画のダウンロードリンクを返します。

## ✨ 主な機能

### 🤖 AI による透かし除去
- **智能検出**: AI が自動的に Sora2 動画の透かしを検出・除去
- **品質維持**: 透かしを除去しながら元の動画品質を維持
- **高速処理**: 5秒以内に処理を完了し、透かしなし動画リンクを返す

### 🔧 高速統合
- **シンプルな設定**: 設定ファイルと API キーを追加するだけで完了
- **幅広い互換性**: すべての MCP 互換ツール（Claude Desktop、OpenAI、Cursor、Dify、n8n など）をサポート
- **即座に使用可能**: 設定後すぐに使用でき、追加の開発は不要

### 🔒 安全で信頼性が高い
- **UUID 認証**: UUID ベースの認証メカニズム
- **レート制限**: 悪用を防止し、サービスの安定性を確保
- **使用状況追跡**: API の使用状況とクォータをリアルタイムで追跡

### 📊 共有サブスクリプション
- **統一クォータ**: API アクセスと Web 版は同じサブスクリプションクォータを共有
- **柔軟な使用**: 複数のプラットフォームやツールで同じサブスクリプションサービスを使用可能

## 📖 API リファレンス

### エンドポイント

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### 利用可能なツール

#### remove_watermark

Sora2 動画から透かしを除去し、クリーンなダウンロードリンクを取得します。OpenAI Sora 動画 URL をサポートします。

**入力パラメータ：**
- `videoUrl` (string): 処理する Sora2 動画 URL

**出力：**
以下の情報を含む JSON オブジェクトを返します：
- `videoUrl`: 透かしなし動画ダウンロードリンク
- `thumbnailUrl`: 動画サムネイルリンク
- `videoInfo`: 詳細な動画情報

**例：**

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

### エラーコード

| エラーコード | 説明 |
|------------|------|
| -32001 | ユーザーが見つかりません |
| -32003 | サブスクリプションが必要または使用制限に達しました |
| -32004 | 動画処理に失敗しました |

## 🛠️ サポートプラットフォーム

- ✅ Claude Desktop
- ✅ OpenAI (MCP 互換)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ その他の MCP 互換ツール

## 💡 使用例

### 使用例1: Sora2動画の一括処理
Claude Desktop では、複数の Sora2 動画を一度に処理できます：

```
以下の Sora2 動画を処理して透かしを除去してください：
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### 使用例2: 自動化ワークフローへの統合
n8n や Dify では、透かし除去機能を自動化ワークフローに統合し、一括処理や自動操作を実現できます。

### 使用例3: Cursor 開発アシスタント
Cursor でプロジェクトを開発する際、開発環境を離れることなく、AI アシスタントに直接 Sora2 動画の透かし除去タスクを依頼できます。

## 📝 注意事項

1. **API キーの安全性**: API キーを安全に保管し、他人と共有したり、公開リポジトリにコミットしたりしないでください
2. **クォータ制限**: API の使用はサブスクリプションクォータ制限の対象です。責任を持ってご使用ください
3. **動画形式**: 現在は Sora2 動画 URL（sora.chatgpt.com/share/xxx 形式）のみサポートしています
4. **処理時間**: ほとんどの動画は 5 秒以内に処理されます
5. **データセキュリティ**: 処理された動画は 24 時間後にサーバーから自動的に削除されます

## ❓ よくある質問

### Q: API キーはどこで取得できますか？
A: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp) にアクセスし、メールアドレスを入力して API キーを生成できます。

### Q: API キーが有効かどうかをテストするにはどうすればよいですか？
A: MCP API ページでキーを生成した後、ページ上の「APIキーをテスト」機能を使用してキーの有効性を確認できます。

### Q: API の使用は課金されますか？
A: API の使用は Web 版と同じサブスクリプションクォータを共有します。具体的な価格については[価格ページ](https://sora.thirdme.com/#pricing)を参照してください。

### Q: 他の動画プラットフォームはサポートしていますか？
A: 現在は主に Sora2 動画（sora.chatgpt.com）をサポートしています。今後、より多くのプラットフォームがサポートされる可能性があります。

### Q: サブスクリプションとクォータの問題はどのように処理すればよいですか？
A: API アクセスは Web 版と同じサブスクリプションサービスを使用します。Web 版でサブスクリプションを管理し、使用状況を確認できます。

## 📧 サポートとフィードバック

使用中に問題が発生した場合や、ご提案がございましたら、お気軽にお問い合わせください：

- 📧 メール: support@thirdme.com
- 🌐 ウェブサイト: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 API ドキュメント: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 ライセンス

このサービスは Sora Watermark Remover の利用規約およびプライバシーポリシーに従います。

---

**🎉 MCP API を使用して AI ワークフローをより強力にしましょう！**

