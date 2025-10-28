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

# MCP API - Serviço de Remoção de Marca d'Água de Vídeo Sora2

## 🎯 Introdução do Produto

MCP API é um serviço de remoção de marca d'água de vídeo Sora2 baseado no Model Context Protocol (MCP), permitindo a integração perfeita da funcionalidade de remoção de marca d'água de vídeo Sora2 nos fluxos de trabalho de ferramentas principais compatíveis com MCP, como Claude Desktop, OpenAI, Cursor, Dify, n8n e muito mais. Comece em minutos com autenticação simples de chave API.

🌐 **Página de Documentação Oficial**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 Início Rápido

### Passo 1: Obter Chave API

1. Visite a [página MCP API](https://sora.thirdme.com/mcp)
2. Digite seu endereço de e-mail
3. Clique no botão "Gerar Chave API"
4. Copie a chave API gerada (Mantenha-a segura, está vinculada à sua assinatura e cota de uso)

> ⚠️ **Importante**: Mantenha sua chave API segura. Gerar uma nova chave substituirá sua chave existente. Se regenerar, atualize sua configuração MCP.

### Passo 2: Configurar Claude Desktop

Adicione a seguinte configuração ao seu arquivo de configuração do Claude Desktop `mcp.json`:

**Localizações do Arquivo de Configuração:**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**Configuração:**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> Substitua `YOUR_API_KEY` pela sua chave API real obtida no Passo 1.

### Passo 3: Usar no Claude

Após a configuração, reinicie o Claude Desktop, então você pode pedir diretamente ao Claude para remover marcas d'água de vídeos Sora2:

**Exemplo de Conversa:**

```
Por favor, remova a marca d'água deste vídeo Sora2: https://sora.chatgpt.com/share/xxx
```

Claude chamará automaticamente a API MCP para processar o vídeo e retornar um link de download para o vídeo sem marca d'água.

## ✨ Funcionalidades Principais

### 🤖 Remoção de Marca d'Água por IA
- **Detecção Inteligente**: IA identifica e remove automaticamente marcas d'água de vídeos Sora2
- **Preservar Qualidade**: Manter a qualidade original do vídeo ao remover marcas d'água
- **Processamento Rápido**: Processamento completo em 5 segundos, retorno de links de vídeo sem marca d'água

### 🔧 Integração Rápida
- **Configuração Simples**: Basta adicionar arquivo de configuração e chave API
- **Ampla Compatibilidade**: Suporta todas as ferramentas compatíveis com MCP (Claude Desktop, OpenAI, Cursor, Dify, n8n, etc.)
- **Pronto para Uso**: Pronto para usar imediatamente após a configuração, sem desenvolvimento adicional necessário

### 🔒 Seguro e Confiável
- **Autenticação UUID**: Mecanismo de autenticação baseado em UUID
- **Limitação de Taxa**: Previne abusos e garante estabilidade do serviço
- **Rastreamento de Uso**: Rastreamento em tempo real do uso da API e cotas

### 📊 Assinatura Compartilhada
- **Cota Unificada**: Acesso via API e versão web compartilham a mesma cota de assinatura
- **Uso Flexível**: Use o mesmo serviço de assinatura em múltiplas plataformas e ferramentas

## 📖 Referência da API

### Endpoint

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### Ferramentas Disponíveis

#### remove_watermark

Remova marca d'água de vídeo Sora2 e obtenha o link de download limpo. Suporta URLs de vídeo OpenAI Sora.

**Parâmetros de Entrada:**
- `videoUrl` (string): A URL do vídeo Sora2 a ser processada

**Saída:**
Retorna um objeto JSON contendo:
- `videoUrl`: Link de download do vídeo sem marca d'água
- `thumbnailUrl`: Link da miniatura do vídeo
- `videoInfo`: Informações detalhadas do vídeo

**Exemplo:**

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

### Códigos de Erro

| Código de Erro | Descrição |
|----------------|-----------|
| -32001 | Usuário não encontrado |
| -32003 | Assinatura necessária ou limite de uso atingido |
| -32004 | Falha ao processar o vídeo |

## 🛠️ Plataformas Suportadas

- ✅ Claude Desktop
- ✅ OpenAI (Compatível com MCP)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ Outras Ferramentas Compatíveis com MCP

## 💡 Casos de Uso

### Caso de Uso 1: Processamento em Lote de Vídeos Sora2
No Claude Desktop, você pode processar vários vídeos Sora2 de uma vez:

```
Por favor, processe e remova marcas d'água dos seguintes vídeos Sora2:
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### Caso de Uso 2: Integrar em Fluxos de Trabalho de Automação
No n8n ou Dify, você pode integrar a remoção de marca d'água em seus fluxos de trabalho de automação para processamento em lote e operações automatizadas.

### Caso de Uso 3: Assistente de Desenvolvimento Cursor
Ao desenvolver projetos no Cursor, você pode pedir diretamente ao assistente de IA para lidar com tarefas de remoção de marca d'água de vídeo Sora2 sem sair do ambiente de desenvolvimento.

## 📝 Notas

1. **Segurança da Chave API**: Mantenha sua chave API segura, não a compartilhe com outros ou a commite em repositórios públicos
2. **Limites de Cota**: O uso da API está sujeito aos limites de cota de assinatura, por favor use com responsabilidade
3. **Formato de Vídeo**: Atualmente suporta apenas URLs de vídeo Sora2 (formato sora.chatgpt.com/share/xxx)
4. **Tempo de Processamento**: A maioria dos vídeos é processada em 5 segundos
5. **Segurança de Dados**: Vídeos processados são automaticamente excluídos do servidor após 24 horas

## ❓ FAQ

### Q: Onde posso obter uma chave API?
A: Visite [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp), digite seu endereço de e-mail para gerar uma chave API.

### Q: Como testar se a chave API é válida?
A: Após gerar uma chave na página MCP API, você pode usar o recurso "Testar Chave API" na página para verificar a validade da chave.

### Q: O uso da API é cobrado?
A: O uso da API compartilha a mesma cota de assinatura da versão web. Consulte a [página de preços](https://sora.thirdme.com/#pricing) para preços específicos.

### Q: Vocês suportam outras plataformas de vídeo?
A: Atualmente suporta principalmente vídeos Sora2 (sora.chatgpt.com), mais plataformas podem ser suportadas no futuro.

### Q: Como lidar com problemas de assinatura e cota?
A: O acesso via API usa o mesmo serviço de assinatura da versão web. Você pode gerenciar assinaturas e visualizar o uso na versão web.

## 📧 Suporte e Feedback

Se você encontrar problemas durante o uso ou tiver sugestões, entre em contato conosco:

- 📧 E-mail: support@thirdme.com
- 🌐 Site: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 Documentação da API: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 Licença

Este serviço segue os Termos de Serviço e a Política de Privacidade do Sora Watermark Remover.

---

**🎉 Comece a usar MCP API e torne seus fluxos de trabalho de IA mais poderosos!**

