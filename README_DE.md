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

# MCP API - Sora2-Video-Wasserzeichen-Entfernung

## 🎯 Produkteinführung

MCP API ist ein Sora2-Video-Wasserzeichen-Entfernungsdienst auf Basis des Model Context Protocol (MCP), der eine nahtlose Integration der Sora2-Video-Wasserzeichen-Entfernungsfunktion in Workflows beliebter MCP-kompatibler Tools wie Claude Desktop, OpenAI, Cursor, Dify, n8n und mehr ermöglicht. Mit einfacher API-Schlüssel-Authentifizierung in wenigen Minuten loslegen.

🌐 **Offizielle Dokumentationsseite**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 Schnellstart

### Schritt 1: API-Schlüssel erhalten

1. Besuchen Sie die [MCP API-Seite](https://sora.thirdme.com/mcp)
2. Geben Sie Ihre E-Mail-Adresse ein
3. Klicken Sie auf die Schaltfläche "API-Schlüssel generieren"
4. Kopieren Sie den generierten API-Schlüssel (Bewahren Sie ihn sicher auf, er ist mit Ihrem Abonnement und Ihrem Nutzungskontingent verknüpft)

> ⚠️ **Wichtig**: Bewahren Sie Ihren API-Schlüssel sicher auf. Das Generieren eines neuen Schlüssels ersetzt Ihren bestehenden Schlüssel. Wenn Sie erneut generieren, aktualisieren Sie bitte Ihre MCP-Konfiguration.

### Schritt 2: Claude Desktop konfigurieren

Fügen Sie die folgende Konfiguration zu Ihrer Claude Desktop-Konfigurationsdatei `mcp.json` hinzu:

**Konfigurationsdatei-Speicherorte:**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**Konfiguration:**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> Ersetzen Sie `YOUR_API_KEY` durch Ihren tatsächlichen API-Schlüssel aus Schritt 1.

### Schritt 3: In Claude verwenden

Nach der Konfiguration starten Sie Claude Desktop neu, dann können Sie Claude direkt bitten, Wasserzeichen von Sora2-Videos zu entfernen:

**Beispielkonversation:**

```
Bitte entfernen Sie das Wasserzeichen von diesem Sora2-Video: https://sora.chatgpt.com/share/xxx
```

Claude ruft automatisch die MCP API auf, um das Video zu verarbeiten und gibt einen Download-Link für das video ohne Wasserzeichen zurück.

## ✨ Hauptfunktionen

### 🤖 KI-gestützte Wasserzeichen-Entfernung
- **Intelligente Erkennung**: KI erkennt und entfernt automatisch Wasserzeichen von Sora2-Videos
- **Qualität erhalten**: Beibehalten der ursprünglichen Videoqualität beim Entfernen von Wasserzeichen
- **Schnelle Verarbeitung**: Verarbeitung in 5 Sekunden abgeschlossen, Rückgabe von Links zu Videos ohne Wasserzeichen

### 🔧 Schnelle Integration
- **Einfache Konfiguration**: Nur Konfigurationsdatei und API-Schlüssel hinzufügen
- **Breite Kompatibilität**: Unterstützt alle MCP-kompatiblen Tools (Claude Desktop, OpenAI, Cursor, Dify, n8n usw.)
- **Plug-and-Play**: Nach der Konfiguration sofort einsatzbereit, keine zusätzliche Entwicklung erforderlich

### 🔒 Sicher und zuverlässig
- **UUID-Authentifizierung**: UUID-basierter Authentifizierungsmechanismus
- **Ratenbegrenzung**: Verhindert Missbrauch und gewährleistet Dienststabilität
- **Nutzungsverfolgung**: Echtzeit-Tracking von API-Nutzung und Kontingenten

### 📊 Geteiltes Abonnement
- **Einheitliches Kontingent**: API-Zugriff und Web-Version teilen sich dasselbe Abonnementkontingent
- **Flexible Nutzung**: Verwenden Sie denselben Abonnementdienst auf mehreren Plattformen und Tools

## 📖 API-Referenz

### Endpunkt

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### Verfügbare Tools

#### remove_watermark

Entfernen Sie Wasserzeichen von Sora2-Videos und erhalten Sie den sauberen Download-Link. Unterstützt OpenAI Sora-Video-URLs.

**Eingabeparameter:**
- `videoUrl` (string): Die zu verarbeitende Sora2-Video-URL

**Ausgabe:**
Gibt ein JSON-Objekt zurück, das enthält:
- `videoUrl`: Download-Link für video ohne Wasserzeichen
- `thumbnailUrl`: Video-Miniaturansicht-Link
- `videoInfo`: Detaillierte Videoinformationen

**Beispiel:**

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

### Fehlercodes

| Fehlercode | Beschreibung |
|------------|--------------|
| -32001 | Benutzer nicht gefunden |
| -32003 | Abonnement erforderlich oder Nutzungslimit erreicht |
| -32004 | Video-Verarbeitung fehlgeschlagen |

## 🛠️ Unterstützte Plattformen

- ✅ Claude Desktop
- ✅ OpenAI (MCP-kompatibel)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ Andere MCP-kompatible Tools

## 💡 Anwendungsfälle

### Anwendungsfall 1: Sora2-Videos stapelweise verarbeiten
In Claude Desktop können Sie mehrere Sora2-Videos gleichzeitig verarbeiten:

```
Bitte verarbeiten Sie die folgenden Sora2-Videos und entfernen Sie Wasserzeichen:
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### Anwendungsfall 2: In Automatisierungs-Workflows integrieren
In n8n oder Dify können Sie die Wasserzeichen-Entfernung in Ihre Automatisierungs-Workflows integrieren, um Stapelverarbeitung und automatisierte Operationen durchzuführen.

### Anwendungsfall 3: Cursor-Entwicklungsassistent
Beim Entwickeln von Projekten in Cursor können Sie den KI-Assistenten direkt bitten, Sora2-Video-Wasserzeichen-Entfernungsaufgaben zu übernehmen, ohne die Entwicklungsumgebung zu verlassen.

## 📝 Hinweise

1. **API-Schlüssel-Sicherheit**: Bewahren Sie Ihren API-Schlüssel sicher auf, teilen Sie ihn nicht mit anderen und committen Sie ihn nicht in öffentliche Repositorys
2. **Kontingentgrenzen**: Die API-Nutzung unterliegt den Abonnementkontingentgrenzen, bitte verwenden Sie sie verantwortungsbewusst
3. **Videoformat**: Derzeit werden nur Sora2-Video-URLs unterstützt (sora.chatgpt.com/share/xxx-Format)
4. **Verarbeitungszeit**: Die meisten Videos werden innerhalb von 5 Sekunden verarbeitet
5. **Datensicherheit**: Verarbeitete Videos werden nach 24 Stunden automatisch vom Server gelöscht

## ❓ Häufig gestellte Fragen

### F: Wo kann ich einen API-Schlüssel erhalten?
A: Besuchen Sie [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp), geben Sie Ihre E-Mail-Adresse ein, um einen API-Schlüssel zu generieren.

### F: Wie kann ich testen, ob der API-Schlüssel gültig ist?
A: Nachdem Sie einen Schlüssel auf der MCP API-Seite generiert haben, können Sie die Funktion "API-Schlüssel testen" auf der Seite verwenden, um die Gültigkeit des Schlüssels zu überprüfen.

### F: Wird die API-Nutzung berechnet?
A: Die API-Nutzung teilt sich dasselbe Abonnementkontingent wie die Web-Version. Bitte sehen Sie auf der [Preisseite](https://sora.thirdme.com/#pricing) nach den spezifischen Preisen.

### F: Unterstützen Sie andere Video-Plattformen?
A: Derzeit werden hauptsächlich Sora2-Videos (sora.chatgpt.com) unterstützt. In Zukunft könnten weitere Plattformen unterstützt werden.

### F: Wie gehe ich mit Abonnement- und Kontingentproblemen um?
A: Der API-Zugriff verwendet denselben Abonnementdienst wie die Web-Version. Sie können Abonnements verwalten und die Nutzung in der Web-Version einsehen.

## 📧 Support & Feedback

Wenn Sie Probleme während der Nutzung haben oder Vorschläge haben, kontaktieren Sie uns bitte:

- 📧 E-Mail: support@thirdme.com
- 🌐 Website: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 API-Dokumentation: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 Lizenz

Dieser Dienst folgt den Nutzungsbedingungen und der Datenschutzrichtlinie von Sora Watermark Remover.

---

**🎉 Beginnen Sie mit der Verwendung von MCP API und machen Sie Ihre KI-Workflows leistungsfähiger!**

