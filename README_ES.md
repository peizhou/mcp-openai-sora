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

# MCP API - Servicio de Eliminación de Marca de Agua de Video Sora2

## 🎯 Introducción del Producto

MCP API es un servicio de eliminación de marca de agua de video Sora2 basado en el Protocolo de Contexto de Modelo (MCP), que permite la integración perfecta de la funcionalidad de eliminación de marca de agua de video Sora2 en los flujos de trabajo de herramientas principales compatibles con MCP como Claude Desktop, OpenAI, Cursor, Dify, n8n y más. Comience en minutos con autenticación simple de clave API.

🌐 **Página de Documentación Oficial**: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 🚀 Inicio Rápido

### Paso 1: Obtener Clave API

1. Visite la [página MCP API](https://sora.thirdme.com/mcp)
2. Ingrese su dirección de correo electrónico
3. Haga clic en el botón "Generar Clave API"
4. Copie la clave API generada (Guárdela de forma segura, está vinculada a su suscripción y cuota de uso)

> ⚠️ **Importante**: Mantenga su clave API segura. Generar una nueva clave reemplazará su clave existente. Si regenera, actualice su configuración MCP.

### Paso 2: Configurar Claude Desktop

Agregue la siguiente configuración a su archivo de configuración de Claude Desktop `mcp.json`:

**Ubicaciones del Archivo de Configuración:**
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

**Configuración:**

```json
{
  "mcpServers": {
    "sora-watermark-remover": {
      "url": "https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY"
    }
  }
}
```

> Reemplace `YOUR_API_KEY` con su clave API real obtenida en el Paso 1.

### Paso 3: Usar en Claude

Después de la configuración, reinicie Claude Desktop, luego puede pedirle directamente a Claude que elimine marcas de agua de videos Sora2:

**Conversación de Ejemplo:**

```
Por favor, elimina la marca de agua de este video Sora2: https://sora.chatgpt.com/share/xxx
```

Claude llamará automáticamente a la API MCP para procesar el video y devolver un enlace de descarga al video sin marca de agua.

## ✨ Características Principales

### 🤖 Eliminación de Marca de Agua Impulsada por IA
- **Detección Inteligente**: La IA identifica y elimina automáticamente las marcas de agua de los videos Sora2
- **Preservar Calidad**: Mantener la calidad original del video mientras se eliminan las marcas de agua
- **Procesamiento Rápido**: Procesamiento completo en 5 segundos, devuelve enlaces de video sin marca de agua

### 🔧 Integración Rápida
- **Configuración Simple**: Solo agregue archivo de configuración y clave API
- **Compatibilidad Amplia**: Compatible con todas las herramientas compatibles con MCP (Claude Desktop, OpenAI, Cursor, Dify, n8n, etc.)
- **Plug and Play**: Listo para usar inmediatamente después de la configuración, no se requiere desarrollo adicional

### 🔒 Seguro y Confiable
- **Autenticación UUID**: Mecanismo de autenticación basado en UUID
- **Limitación de Velocidad**: Previene el abuso y asegura la estabilidad del servicio
- **Seguimiento de Uso**: Seguimiento en tiempo real del uso de la API y cuotas

### 📊 Suscripción Compartida
- **Cuota Unificada**: El acceso a la API y la versión web comparten la misma cuota de suscripción
- **Uso Flexible**: Use el mismo servicio de suscripción en múltiples plataformas y herramientas

## 📖 Referencia de API

### Punto Final

```
GET/POST https://sora.thirdme.com/api/mcp-sse?key=YOUR_API_KEY
```

### Herramientas Disponibles

#### remove_watermark

Elimine la marca de agua del video Sora2 y obtenga el enlace de descarga limpio. Soporta URLs de video OpenAI Sora.

**Parámetros de Entrada:**
- `videoUrl` (string): La URL del video Sora2 a procesar

**Salida:**
Devuelve un objeto JSON que contiene:
- `videoUrl`: Enlace de descarga del video sin marca de agua
- `thumbnailUrl`: Enlace de miniatura del video
- `videoInfo`: Información detallada del video

**Ejemplo:**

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

### Códigos de Error

| Código de Error | Descripción |
|----------------|-------------|
| -32001 | Usuario no encontrado |
| -32003 | Se requiere suscripción o se alcanzó el límite de uso |
| -32004 | Error al procesar el video |

## 🛠️ Plataformas Soportadas

- ✅ Claude Desktop
- ✅ OpenAI (Compatible con MCP)
- ✅ Cursor
- ✅ Dify
- ✅ n8n
- ✅ Otras Herramientas Compatibles con MCP

## 💡 Casos de Uso

### Caso de Uso 1: Procesar Videos Sora2 por Lotes
En Claude Desktop, puede procesar múltiples videos Sora2 a la vez:

```
Por favor, procesa y elimina las marcas de agua de los siguientes videos Sora2:
1. https://sora.chatgpt.com/share/video1
2. https://sora.chatgpt.com/share/video2
3. https://sora.chatgpt.com/share/video3
```

### Caso de Uso 2: Integrar en Flujos de Trabajo de Automatización
En n8n o Dify, puede integrar la eliminación de marcas de agua en sus flujos de trabajo de automatización para procesamiento por lotes y operaciones automatizadas.

### Caso de Uso 3: Asistente de Desarrollo Cursor
Al desarrollar proyectos en Cursor, puede pedirle directamente al asistente de IA que maneje tareas de eliminación de marcas de agua de videos Sora2 sin salir del entorno de desarrollo.

## 📝 Notas

1. **Seguridad de la Clave API**: Mantenga su clave API segura, no la comparta con otros ni la suba a repositorios públicos
2. **Límites de Cuota**: El uso de la API está sujeto a límites de cuota de suscripción, úsela responsablemente
3. **Formato de Video**: Actualmente solo soporta URLs de video Sora2 (formato sora.chatgpt.com/share/xxx)
4. **Tiempo de Procesamiento**: La mayoría de los videos se procesan en 5 segundos
5. **Seguridad de Datos**: Los videos procesados se eliminan automáticamente del servidor después de 24 horas

## ❓ Preguntas Frecuentes

### P: ¿Dónde puedo obtener una clave API?
R: Visite [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp), ingrese su dirección de correo electrónico para generar una clave API.

### P: ¿Cómo probar si la clave API es válida?
R: Después de generar una clave en la página MCP API, puede usar la función "Probar Clave API" en la página para verificar la validez de la clave.

### P: ¿El uso de la API tiene costo?
R: El uso de la API comparte la misma cuota de suscripción que la versión web. Consulte la [página de precios](https://sora.thirdme.com/#pricing) para ver los precios específicos.

### P: ¿Soportan otras plataformas de video?
R: Actualmente se soportan principalmente videos Sora2 (sora.chatgpt.com), se pueden soportar más plataformas en el futuro.

### P: ¿Cómo manejar problemas de suscripción y cuota?
R: El acceso a la API utiliza el mismo servicio de suscripción que la versión web. Puede administrar suscripciones y ver el uso en la versión web.

## 📧 Soporte y Comentarios

Si encuentra algún problema durante el uso o tiene alguna sugerencia, contáctenos:

- 📧 Correo: support@thirdme.com
- 🌐 Sitio Web: [https://sora.thirdme.com](https://sora.thirdme.com)
- 📄 Documentación API: [https://sora.thirdme.com/mcp](https://sora.thirdme.com/mcp)

## 📄 Licencia

Este servicio sigue los Términos de Servicio y la Política de Privacidad de Sora Watermark Remover.

---

**🎉 ¡Comience a usar MCP API y haga sus flujos de trabajo de IA más poderosos!**

