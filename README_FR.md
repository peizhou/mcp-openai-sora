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

# MCP API - Service de Suppression de Filigrane Vidéo Sora2

## 🎯 Introduction du Produit

MCP API est un service de suppression de filigrane vidéo Sora2 basé sur le protocole Model Context (MCP), permettant l'intégration transparente de la fonctionnalité de suppression de filigrane vidéo Sora2 dans les workflows d'outils MCP compatibles grand public tels que Claude Desktop, OpenAI, Cursor, Dify, n8n, et plus encore. Commencez en quelques minutes avec une authentification simple par clé API.

🌐 **Page de Documentation Officielle**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 Démarrage Rapide

### Étape 1: Obtenir la Clé API

1. Visitez la [page MCP API](https://sora.thirdme.com/mcp)
2. Entrez votre adresse e-mail
3. Cliquez sur le bouton "Générer la clé API"
4. Copiez la clé API générée (Gardez-la en sécurité, elle est liée à votre abonnement et à votre quota d'utilisation)

> ⚠️ **Important**: Gardez votre clé API en sécurité. La génération d'une nouvelle clé remplacera votre clé existante. Si vous régénérez, veuillez mettre à jour votre configuration MCP.

### Étape 2: Configurer Claude Desktop

Ajoutez la configuration suivante à votre fichier de configuration Claude Desktop `mcp.json`:

**Emplacements du Fichier de Configuration:**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**Configuration:**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> Remplacez `YOUR_API_KEY` par votre clé API réelle obtenue à l'étape 1.

### Étape 3: Utiliser dans Claude

Après la configuration, redémarrez Claude Desktop, puis vous pouvez directement demander à Claude de supprimer les filigranes des vidéos Sora2:

**Exemple de Conversation:**

```
Veuillez supprimer le filigrane de cette vidéo Sora2: https://sora.chatgpt.com/share/xxx
```

Claude appellera automatiquement l'API MCP pour traiter la vidéo et retourner un lien de téléchargement vers la vidéo sans filigrane.

## ✨ Fonctionnalités Principales

### 🤖 Suppression de Filigrane par IA
- **Détection Intelligente**: L'IA identifie et supprime automatiquement les filigranes des vidéos Sora2
- **Préserver la Qualité**: Maintenir la qualité vidéo originale tout en supprimant les filigranes
- **Traitement Rapide**: Traitement complet en 5 secondes, retour des liens de vidéo sans filigrane

### 🔧 Intégration Rapide
- **Configuration Simple**: Il suffit d'ajouter le fichier de configuration et la clé API
- **Compatibilité Large**: Prend en charge tous les outils MCP compatibles (Claude Desktop, OpenAI, Cursor, Dify, n8n, etc.)
- **Prêt à l'Emploi**: Prêt à être utilisé immédiatement après la configuration, aucun développement supplémentaire requis

### 🔒 Sécurisé et Fiable
- **Authentification UUID**: Mécanisme d'authentification basé sur UUID
- **Limitation du Débit**: Empêche les abus et assure la stabilité du service
- **Suivi de l'Utilisation**: Suivi en temps réel de l'utilisation de l'API et des quotas

### 📊 Abonnement Partagé
- **Quota Unifié**: L'accès API et la version Web partagent le même quota d'abonnement
- **Utilisation Flexible**: Utilisez le même service d'abonnement sur plusieurs plateformes et outils

## 📖 Référence API

### Point de Terminaison

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### Outils Disponibles

#### remove_watermark

Supprimez le filigrane de la vidéo Sora2 et obtenez le lien de téléchargement propre. Prend en charge les URL de vidéo OpenAI Sora.

**Paramètres d'Entrée:**
- `videoUrl` (string): L'URL de la vidéo Sora2 à traiter

**Sortie:**
Retourne un objet JSON contenant:
- `videoUrl`: Lien de téléchargement de la vidéo sans filigrane
- `thumbnailUrl`: Lien de la miniature vidéo
- `videoInfo`: Informations détaillées de la vidéo

**Exemple:**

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

### Codes d'Erreur

| Code d'Erreur | Description |
|---------------|-------------|
| -32001 | Utilisateur introuvable |
| -32003 | Abonnement requis ou limite d'utilisation atteinte |
| -32004 | Échec du traitement de la vidéo |

## 🛠️ Plateformes Prises en Charge

- ✅ Claude Desktop
- ✅ OpenAI (MCP Compatible)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ Autres Outils MCP Compatibles

## 💡 Cas d'Utilisation

### Cas d'Utilisation 1: Traitement par Lots de Vidéos Sora2
Dans Claude Desktop, vous pouvez traiter plusieurs vidéos Sora2 à la fois:

```
Veuillez traiter et supprimer les filigranes des vidéos Sora2 suivantes:
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### Cas d'Utilisation 2: Intégrer dans les Workflows d'Automatisation
Dans n8n ou Dify, vous pouvez intégrer la suppression de filigrane dans vos workflows d'automatisation pour le traitement par lots et les opérations automatisées.

### Cas d'Utilisation 3: Assistant de Développement Cursor
Lors du développement de projets dans Cursor, vous pouvez directement demander à l'assistant IA de gérer les tâches de suppression de filigrane de vidéos Sora2 sans quitter l'environnement de développement.

## 📝 Notes

1. **Sécurité de la Clé API**: Gardez votre clé API en sécurité, ne la partagez pas avec d'autres ou ne la commitez pas dans des dépôts publics
2. **Limites de Quota**: L'utilisation de l'API est soumise aux limites de quota d'abonnement, veuillez l'utiliser de manière responsable
3. **Format Vidéo**: Prend actuellement en charge uniquement les URL de vidéo Sora2 (format sora.chatgpt.com/share/xxx)
4. **Temps de Traitement**: La plupart des vidéos sont traitées en 5 secondes
5. **Sécurité des Données**: Les vidéos traitées sont automatiquement supprimées du serveur après 24 heures

## ❓ FAQ

### Q: Où puis-je obtenir une clé API?
A: Visitez [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp), entrez votre adresse e-mail pour générer une clé API.

### Q: Comment tester si la clé API est valide?
A: Après avoir généré une clé sur la page MCP API, vous pouvez utiliser la fonctionnalité "Tester la clé API" sur la page pour vérifier la validité de la clé.

### Q: L'utilisation de l'API est-elle facturée?
A: L'utilisation de l'API partage le même quota d'abonnement que la version Web. Veuillez consulter la [page des prix](https://sora.thirdme.com/#pricing) pour les prix spécifiques.

### Q: Prenez-vous en charge d'autres plateformes vidéo?
A: Prend actuellement en charge principalement les vidéos Sora2 (sora.chatgpt.com), d'autres plateformes pourraient être prises en charge à l'avenir.

### Q: Comment gérer les problèmes d'abonnement et de quota?
A: L'accès API utilise le même service d'abonnement que la version Web. Vous pouvez gérer les abonnements et consulter l'utilisation sur la version Web.

## 📧 Support et Retour

Si vous rencontrez des problèmes lors de l'utilisation ou avez des suggestions, contactez-nous:

- 📧 E-mail: support@thirdme.com
- 🌐 Site Web: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 Documentation API: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 Licence

Ce service suit les conditions d'utilisation et la politique de confidentialité de Sora Watermark Remover.

---

**🎉 Commencez à utiliser MCP API et rendez vos workflows IA plus puissants !**

