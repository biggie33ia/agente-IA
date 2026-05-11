# Asistente IA Personal

Un asistente de inteligencia artificial personal, privado y portable con reconocimiento de voz y ejecución de comandos.

## Características

- Chat con IA usando GPT-4o-mini (sin necesidad de API keys propias)
- Reconocimiento de voz en español
- Base de datos SQLite local para total privacidad
- Sistema de tareas y recordatorios
- Ejecuta acciones mediante comandos de voz o texto
- Interfaz moderna en modo oscuro
- Totalmente portable (puede correr desde USB)

## Requisitos

- Node.js 18+ instalado
- Navegador moderno (Chrome, Edge, Safari)
- 4GB RAM mínimo
- Conexión a internet (para usar modelos en la nube)

## Instalación

### 1. Instalar dependencias

```bash
npm install
```

### 2. Configurar variables de entorno (opcional)

Copia el archivo `.env.example` a `.env.local`:

```bash
cp .env.example .env.local
```

**NOTA:** No necesitas agregar API keys. El proyecto usa Vercel AI Gateway que maneja la autenticación automáticamente.

### 3. Ejecutar el proyecto

```bash
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Uso

### Comandos de Texto

Escribe en el chat cualquier pregunta o comando:

- "Crea una tarea para mañana llamar a Juan"
- "Muéstrame mis tareas pendientes"
- "Completa la tarea número 1"
- "Dame información del sistema"
- "¿Qué tiempo hace hoy?"

### Comandos de Voz

1. Haz clic en el botón del micrófono
2. Habla tu comando en español
3. El texto aparecerá automáticamente
4. Presiona Enter o el botón de enviar

### Acciones Disponibles

El asistente puede ejecutar las siguientes acciones:

- **Crear tareas**: Guarda recordatorios y tareas pendientes
- **Listar tareas**: Muestra todas tus tareas
- **Completar tareas**: Marca tareas como completadas
- **Eliminar tareas**: Borra tareas específicas
- **Info del sistema**: Estadísticas de uso

## Base de Datos

Todos los datos se guardan localmente en una base de datos SQLite:

- Ubicación por defecto: `./data/assistant.db`
- Contiene: conversaciones, tareas, recordatorios
- 100% privado, nunca sale de tu dispositivo

## Hacer Portable (USB)

Para correr desde un USB:

1. Copia toda la carpeta del proyecto a tu USB
2. En el USB, crea un script `start.bat` (Windows) o `start.sh` (Mac/Linux):

**Windows (start.bat):**
```bat
@echo off
npm run dev
pause
```

**Mac/Linux (start.sh):**
```bash
#!/bin/bash
npm run dev
```

3. Ejecuta el script cuando conectes el USB
4. Todos los datos se guardarán en el USB

## Estructura del Proyecto

```
.
├── app/
│   ├── api/
│   │   ├── chat/route.ts       # Endpoint del chat con IA
│   │   └── conversations/route.ts  # Gestión de conversaciones
│   ├── page.tsx                # Interfaz principal
│   ├── layout.tsx              # Layout de la app
│   └── globals.css             # Estilos globales
├── lib/
│   ├── db.ts                   # Base de datos SQLite
│   └── voice.ts                # Reconocimiento de voz
├── data/
│   └── assistant.db            # Base de datos (se crea automáticamente)
└── package.json
```

## Tecnologías

- **Next.js 16**: Framework de React
- **Vercel AI SDK**: Integración con modelos de IA
- **SQLite**: Base de datos local
- **Web Speech API**: Reconocimiento de voz
- **Tailwind CSS**: Estilos
- **shadcn/ui**: Componentes UI

## Uso Offline (Próximamente)

Para usar sin internet necesitarás:

1. Instalar Ollama: https://ollama.ai
2. Descargar un modelo local:
   ```bash
   ollama pull llama3.2
   ```
3. Actualizar el código para usar Ollama en lugar de la API cloud

## Solución de Problemas

### El reconocimiento de voz no funciona
- Usa Chrome o Edge (mejor compatibilidad)
- Permite permisos de micrófono cuando lo solicite
- Verifica que tu micrófono funcione

### Error de base de datos
- Verifica que la carpeta `data/` tenga permisos de escritura
- Elimina `data/assistant.db` y reinicia la app

### No conecta con la IA
- Verifica tu conexión a internet
- El AI Gateway de Vercel requiere conexión

## Personalización

Puedes modificar:

- **Modelo de IA**: Cambia en `app/api/chat/route.ts`
- **Idioma de voz**: Modifica `recognition.lang` en `lib/voice.ts`
- **Tema visual**: Edita colores en `app/globals.css`

## Seguridad y Privacidad

- Todos los datos se guardan localmente
- No se envían datos a servidores externos (excepto consultas a la IA)
- La base de datos no está encriptada por defecto
- Para mayor seguridad, puedes encriptar la carpeta `data/`

## Soporte

Si encuentras problemas:
1. Revisa los logs de la consola del navegador
2. Verifica que todas las dependencias estén instaladas
3. Asegúrate de tener Node.js 18 o superior

## Licencia

MIT - Uso personal y comercial permitido
