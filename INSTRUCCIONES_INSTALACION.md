# 🤖 Asistente IA Personal con Control del Sistema

## Requisitos Previos

### 1. Python 3.8+
Verifica que tengas Python instalado:
```bash
python --version
```

Si no lo tienes, descárgalo de: https://www.python.org/downloads/

### 2. Node.js y npm (para la interfaz web)
```bash
node --version
npm --version
```

Descarga de: https://nodejs.org/

### 3. Ollama (Modelo de IA Local)
Descarga e instala Ollama desde: https://ollama.ai

Después de instalar, descarga un modelo ligero:
```bash
ollama pull llama3.2:1b
```

Para un modelo más potente (requiere más RAM):
```bash
ollama pull llama3.2:3b
```

---

## Instalación Paso a Paso

### Paso 1: Instalar dependencias de Python

```bash
pip install requests speechrecognition pyaudio pydub
```

**Nota para PyAudio:**
- **Windows**: `pip install pyaudio`
- **Mac**: `brew install portaudio && pip install pyaudio`
- **Linux**: `sudo apt-get install python3-pyaudio && pip install pyaudio`

### Paso 2: Instalar dependencias de Node.js

```bash
npm install
```

### Paso 3: Verificar instalación de Ollama

```bash
ollama list
```

Deberías ver `llama3.2:1b` o el modelo que descargaste.

---

## Cómo Ejecutar el Asistente

### Opción 1: Solo Backend Python (Sin interfaz web)

1. Prueba el controlador del sistema:
```bash
python scripts/assistant_backend.py
```

2. Prueba Ollama:
```bash
python scripts/ollama_integration.py
```

3. Prueba reconocimiento de voz:
```bash
python scripts/voice_recognition.py
```

### Opción 2: Aplicación Completa (Interfaz + Backend)

1. Inicia Ollama (debe estar corriendo en segundo plano):
```bash
ollama serve
```

2. En otra terminal, inicia la aplicación web:
```bash
npm run dev
```

3. Abre tu navegador en: http://localhost:3000

---

## Comandos que Puedes Usar

### Texto o Voz:

- **"Abre Chrome"** → Abre el navegador Chrome
- **"Abre la calculadora"** → Abre la calculadora del sistema
- **"Crea una tarea: Llamar a Juan mañana"** → Crea una tarea
- **"Lista mis tareas"** → Muestra todas tus tareas
- **"Ejecuta el comando: dir"** (Windows) o **"ls"** (Mac/Linux)
- **"Abre el archivo /ruta/al/archivo.txt"**

### Desde Python directamente:

```python
from scripts.assistant_backend import SystemController

controller = SystemController()

# Abrir aplicación
controller.open_application("chrome")

# Ejecutar comando
controller.execute_system_command("echo Hola Mundo")

# Crear tarea
controller.create_task("Comprar leche", "Ir al supermercado")

# Listar tareas
tasks = controller.list_tasks()
print(tasks)
```

---

## Solución de Problemas

### Ollama no se conecta
```bash
# Verifica que Ollama esté corriendo
curl http://localhost:11434/api/tags

# Si no responde, inicia manualmente:
ollama serve
```

### Error de PyAudio
- Windows: Descarga wheel desde https://www.lfd.uci.edu/~gohlke/pythonlibs/#pyaudio
- Mac/Linux: Instala portaudio primero (ver Paso 1)

### El micrófono no funciona
```python
# Lista micrófonos disponibles
python -c "import speech_recognition as sr; print(sr.Microphone.list_microphone_names())"
```

---

## Para Usar desde USB (Portable)

1. Copia toda la carpeta del proyecto a tu USB
2. Instala Ollama en cada computadora donde lo uses
3. Descarga el modelo una vez: `ollama pull llama3.2:1b`
4. La base de datos SQLite (`data/assistant.db`) viaja contigo en el USB
5. Ejecuta `npm run dev` desde cualquier computadora

**Tu historial, tareas y configuración están en el USB y son 100% privados.**

---

## Próximos Pasos

Una vez que todo funcione, puedes:
- Agregar más acciones personalizadas en `assistant_backend.py`
- Cambiar el modelo de Ollama por uno más potente
- Integrar con APIs de email, calendario, etc.
- Crear comandos personalizados específicos para tu flujo de trabajo
