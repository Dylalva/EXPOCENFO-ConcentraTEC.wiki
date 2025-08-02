# 📚 Documentación del Proyecto ConcentraTEC

Bienvenido al centro de documentación del sistema de diagnóstico ergonómico inteligente **ConcentraTEC**. Aquí encontrarás toda la información necesaria para entender, configurar y utilizar el sistema.

## 🗂️ Índice de Documentación

### 📋 Documentación General
- **[README Principal](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC)** - Descripción general del proyecto y arquitectura
- **[Avance Preliminar CDIO](Avance_Preliminar_CDIO)** - Información detallada del proyecto, objetivos y plan de trabajo
- **[Arquitectura del Sistema(ARCHITECTURE)** - Vista técnica de la arquitectura y componentes
- **[Guía de Contribución](CONTRIBUTING)** - Normas para colaborar en el proyecto

### 🔧 Hardware y Componentes
- **[Componentes del Sistema](COMPONENTES)** - Descripción detallada de sensores, microcontroladores y actuadores
- **[Esquemas de Hardware](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/tree/main/hardware)** - Diagramas de conexión y archivos CAD/PCB

### 💻 Software y Desarrollo

#### ESP32 (Microcontrolador)
- **[Código ESP32](CODE-ESP32.md)** - Guía completa para programar y configurar el ESP32
- **[Código Fuente ESP32](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/tree/main/software/ESP32/)** - Archivos de código y configuración

#### Servidor MCP (Backend)
- **[Despliegue en Render](MCP-RENDER.md)** - Guía para desplegar el servidor FastAPI en la nube
- **[Código Fuente MCP](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/tree/main/software/mcp/)** - Archivos del servidor backend

### 🔑 Configuración y APIs
- **[API Key de Gemini](GEMINI_API_KEY)** - Guía paso a paso para obtener y configurar la clave de API de Google Gemini

### 🖼️ Recursos Visuales
- **[Figuras y Capturas](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/tree/main/docs/figures/)** - Imágenes de apoyo para la documentación
  - `api-key.png` - Captura del proceso de generación de API key
  - `pagina-inicio-apikey.png` - Página inicial de AI Studio
  - `pagina-inicio.png` - Interfaz principal

## 🚀 Guía de Inicio Rápido

### Para Desarrolladores
1. **Configuración inicial**: Lee el [Avance Preliminar](Avance_Preliminar_CDIO.md) para entender el contexto
2. **Hardware**: Consulta [Componentes](COMPONENTES) para conocer los sensores necesarios
3. **API Setup**: Sigue la [Guía de API Key](GEMINI_API_KEY) para configurar Gemini
4. **Backend**: Despliega el servidor con [MCP-Render](MCP-RENDER)
5. **ESP32**: Programa el microcontrolador con [CODE-ESP32](CODE-ESP32)

### Para Usuarios Finales
1. **Descripción del sistema**: [README Principal](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/)
2. **Funcionalidades**: [Avance Preliminar](Avance_Preliminar_CDIO) - Sección de objetivos

## 🔄 Flujo del Sistema

```mermaid
flowchart LR
    A[📡 Sensores ESP32] --> B[☁️ Servidor MCP]
    B --> C[🤖 Gemini LLM]
    C --> D[📱 Diagnóstico]
    
    click A "CODE-ESP32.md" "Configuración ESP32"
    click B "MCP-RENDER.md" "Despliegue servidor"
    click C "GEMINI_API_KEY.md" "API Key Gemini"
```

## 📁 Estructura de Archivos

```
docs/
├── README.md                    ← Este archivo
├── Avance_Preliminar_CDIO.md    ← Información completa del proyecto
├── CODE-ESP32.md                ← Guía del microcontrolador
├── COMPONENTES.md               ← Hardware y sensores
├── GEMINI_API_KEY.md            ← Configuración de API
├── MCP-RENDER.md                ← Despliegue del servidor
└── figures/                     ← Imágenes de apoyo
    ├── api-key.png
    ├── pagina-inicio-apikey.png
    └── pagina-inicio.png
```

## 🎯 Casos de Uso por Rol

### 👨‍💻 Desarrollador de Hardware
- [Componentes](COMPONENTES) → [CODE-ESP32](CODE-ESP32) → [Arquitectura](ARCHITECTURE)

### 👩‍💻 Desarrollador de Backend
- [MCP-Render](MCP-RENDER) → [API Key](GEMINI_API_KEY) → [Código MCP](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC/tree/main/software/MCP/)

### 🏢 Implementador del Sistema
- [README Principal](https://github.com/Dylalva/EXPOCENFO-ConcentraTEC) → [Avance Preliminar](Avance_Preliminar_CDIO) → [Guías específicas]

### 🔬 Investigador/Evaluador
- [Avance Preliminar](Avance_Preliminar_CDIO) → [Arquitectura](ARCHITECTURE) → [Componentes](COMPONENTES)

## 🆘 Soporte y Contribución

- **Problemas técnicos**: Consulta la documentación específica del componente
- **Contribuciones**: Lee [CONTRIBUTING.md](CONTRIBUTING)
- **Arquitectura**: Revisa [ARCHITECTURE.md](ARCHITECTURE)