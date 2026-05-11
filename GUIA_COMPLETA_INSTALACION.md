# Guía Completa: Asistente IA Personal con Control Total del Sistema

## Qué puedes hacer con este asistente:

- Controlar tu sistema operativo por voz o texto
- Abrir aplicaciones (Chrome, Notepad, Calculadora, etc.)
- Ejecutar comandos del sistema
- Gestionar archivos y carpetas
- Crear y organizar tareas
- Automatizar rutinas diarias
- Monitorear recursos del sistema en tiempo real
- Enviar emails automáticamente
- Y mucho más

---

## Requisitos Previos

### 1. Python 3.8 o superior
```bash
python --version
```
Si no tienes Python: https://www.python.org/downloads/

### 2. Node.js 18 o superior
```bash
node --version
npm --version
```
Si no tienes Node.js: https://nodejs.org/

### 3. Ollama (Opcional - para modelo local offline)
Descarga: https://ollama.ai

Después de instalar:
```bash
ollama pull llama3.2:1b
```

---

## Instalación Paso a Paso

### PASO 1: Instalar Dependencias de Python

```bash
pip install -r requirements.txt
```

**Si hay error con PyAudio:**
- **Windows**: Descarga wheel desde https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio
- **Mac**: `brew install portaudio && pip install pyaudio`
- **Linux**: `sudo apt-get install python3-pyaudio && pip install pyaudio`

### PASO 2: Instalar Dependencias de Node.js

```bash
npm install
```

### PASO 3: Probar Backend Python

Prueba que todo funcione:

```bash
# Probar controlador del sistema
python scripts/assistant_backend.py

# Probar Ollama (si lo instalaste)
python scripts/ollama_integration.py

# Probar ejecutor de acciones
python scripts/action_executor.py
```

---

## Cómo Usar el Asistente

### OPCIÓN A: Solo Backend Python (Sin interfaz web)

**Modo Interactivo por Texto:**
```bash
python scripts/ai_assistant_main.py
```

**Modo con Voz (Whisper):**
```bash
python scripts/ai_assistant_main.py --whisper
```

Luego puedes escribir comandos como:
- "abre chrome"
- "crea tarea: Llamar a Juan mañana"
- "lista tareas"
- "ejecuta: dir" (Windows) o "ejecuta: ls" (Mac/Linux)

### OPCIÓN B: Interfaz Web Completa (RECOMENDADO)

**Terminal 1 - Iniciar Backend Python:**
```bash
python scripts/web_api_server.py
```
Debe mostrar: "Servidor API del Asistente IA iniciado en http://localhost:5000"

**Terminal 2 - Iniciar Interfaz Web:**
```bash
npm run dev
```

**Terminal 3 (Opcional) - Iniciar Ollama:**
```bash
ollama serve
```

Ahora abre tu navegador en: **http://localhost:3000**

---

## Estructura del Proyecto

```
/
├── scripts/
│   ├── assistant_backend.py          # Control del sistema operativo
│   ├── ollama_integration.py         # Integración con Ollama (IA local)
│   ├── whisper_local.py              # Reconocimiento de voz offline
│   ├── voice_recognition.py          # Reconocimiento de voz online
│   ├── action_executor.py            # Acciones avanzadas del SO
│   ├── email_automation.py           # Automatización de emails
│   ├── custom_actions.py             # Acciones personalizadas
│   ├── ai_assistant_main.py          # Asistente principal (CLI)
│   └── web_api_server.py             # Servidor API para web
├── app/
│   ├── page.tsx                      # Interfaz principal
│   └── api/                          # APIs de Next.js
├── components/
│   ├── system-panel.tsx              # Panel de estadísticas
│   └── action-panel.tsx              # Panel de acciones
├── data/
│   └── assistant.db                  # Base de datos SQLite (se crea automáticamente)
├── requirements.txt                  # Dependencias Python
├── package.json                      # Dependencias Node.js
└── INSTRUCCIONES_INSTALACION.md      # Este archivo
```

---

## Comandos Disponibles

### Por Voz o Texto:

**Abrir Aplicaciones:**
- "Abre Chrome"
- "Abre Firefox"
- "Abre la calculadora"
- "Abre Notepad"
- "Abre Word"
- "Abre Outlook"

**Gestión de Tareas:**
- "Crea una tarea: Comprar leche mañana"
- "Lista mis tareas"
- "Muéstrame mis tareas pendientes"

**Comandos del Sistema:**
- "Ejecuta: dir" (Windows - listar archivos)
- "Ejecuta: ls" (Mac/Linux - listar archivos)
- "Dame información del sistema"

**Acciones Personalizadas:**
- "Ejecuta rutina matutina" (abre Gmail, Calendar, Chrome)
- "Organiza mi carpeta de descargas"
- "Haz un chequeo del sistema"

---

## API Endpoints (Para desarrolladores)

Si quieres integrar el backend Python con otras aplicaciones:

```bash
# Estado del servidor
GET http://localhost:5000/api/health

# Información del sistema
GET http://localhost:5000/api/system/info
GET http://localhost:5000/api/system/stats

# Abrir aplicación
POST http://localhost:5000/api/execute/open-app
Body: {"app_name": "chrome"}

# Ejecutar comando
POST http://localhost:5000/api/execute/command
Body: {"command": "dir"}

# Crear tarea
POST http://localhost:5000/api/tasks
Body: {"title": "Mi tarea", "description": "Descripción"}

# Listar tareas
GET http://localhost:5000/api/tasks

# Chat con Ollama
POST http://localhost:5000/api/ollama/chat
Body: {"message": "Hola", "context": []}
```

---

## Personalizar el Asistente

### Agregar Nuevas Acciones Personalizadas

Edita `scripts/custom_actions.py` y agrega tus propias funciones:

```python
def mi_accion_personalizada(self):
    """Tu acción personalizada"""
    # Abre tus apps favoritas
    self.executor.open_application("spotify")
    self.executor.open_url("https://twitter.com")
    
    return {
        "success": True,
        "message": "Acción personalizada ejecutada"
    }
```

### Cambiar Modelo de Ollama

Edita `scripts/ollama_integration.py` línea 11:

```python
self.model = "llama3.2:3b"  # Para modelo más potente
# o
self.model = "mistral:7b"   # Otro modelo
```

### Agregar Más Aplicaciones

Edita `scripts/assistant_backend.py` en el método `open_application` y agrega tus apps al diccionario `apps_map`.

---

## Para Usar desde USB (Portátil)

1. Copia toda la carpeta a tu USB
2. En cada computadora, solo necesitas:
   - Instalar Python y Node.js
   - Ejecutar `pip install -r requirements.txt`
   - Ejecutar `npm install`
3. Tu base de datos `data/assistant.db` viaja contigo
4. Todos tus datos son privados y portátiles

---

## Solución de Problemas

### El backend Python no se conecta
```bash
# Verifica que esté corriendo
curl http://localhost:5000/api/health

# Si no responde, reinicia:
python scripts/web_api_server.py
```

### Ollama no funciona
```bash
# Verifica instalación
ollama list

# Inicia el servicio
ollama serve

# Descarga un modelo
ollama pull llama3.2:1b
```

### Error de micrófono
```bash
# Lista micrófonos disponibles
python -c "import speech_recognition as sr; print(sr.Microphone.list_microphone_names())"
```

### La interfaz web no carga
```bash
# Limpia e reinstala
rm -rf node_modules package-lock.json
npm install
npm run dev
```

---

## Seguridad y Privacidad

- Todos tus datos se guardan localmente en SQLite
- Si usas Ollama, la IA corre 100% offline
- Nunca se envía información a servidores externos (excepto al usar GPT-4o-mini)
- Tu historial de comandos está solo en tu dispositivo
- Puedes encriptar la base de datos SQLite si lo deseas

---

## Próximos Pasos

Una vez funcionando, puedes:

1. Agregar más automatizaciones en `custom_actions.py`
2. Integrar con tus servicios favoritos (Notion, Todoist, etc.)
3. Crear scripts personalizados para tu flujo de trabajo
4. Configurar emails automáticos
5. Programar tareas recurrentes
6. Añadir reconocimiento de gestos o atajos de teclado

---

## Soporte

Si tienes problemas:

1. Verifica que Python y Node.js estén instalados correctamente
2. Asegúrate de que todas las dependencias estén instaladas
3. Revisa los logs en las terminales
4. Prueba cada componente individualmente primero

---

## Créditos

Este asistente usa:
- Ollama para IA local
- Whisper (OpenAI) para reconocimiento de voz
- Flask para el servidor API
- Next.js para la interfaz
- SQLite para persistencia de datos
- psutil para monitoreo del sistema

¡Disfruta tu asistente IA personal!
