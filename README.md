# BMO — asistente conversacional local 🤖

Proyecto personal en Python, inspirado en el personaje BMO. Combina conversación por voz, un modelo de lenguaje local, síntesis de voz y una capa opcional de visión por cámara. Está pensado para experimentar en un computador y adaptar a Raspberry Pi 5.

> **Qué significa “local”:** voz y conversación se procesan en el equipo con los modelos configurados. La instalación inicial descarga dependencias/modelos y el buscador factual opcional usa DuckDuckGo, por lo que esa función requiere internet y envía la consulta de búsqueda.

## Funciones principales

- **Escucha y transcripción:** `faster-whisper` convierte audio del micrófono a texto.
- **Conversación:** Ollama ejecuta localmente el modelo configurado; el valor usado por defecto es `qwen2.5:1.5b`.
- **Respuesta hablada:** Piper TTS genera voz en español. Si no está instalado el modelo de voz, el programa puede continuar mostrando texto.
- **Visión opcional:** OpenCV detecta rostros y ONNX Runtime extrae embeddings cuando está disponible `data/face_model.onnx`.
- **Memoria y contexto:** guarda estado/contexto localmente y permite ampliar el prompt con `data/brain_context.txt`.
- **Ajustes de dispositivos:** selección de micrófono, cámara y salida de audio; hay una opción sin ventana gráfica para pruebas tipo servicio.
- **Conocimiento factual:** combina una base local con búsquedas opcionales en línea.

## Tecnologías

Python · OpenCV · ONNX Runtime · faster-whisper · Ollama · Piper TTS · NumPy

## Requisitos

- Python instalado y dependencias de `requirements.txt`.
- Ollama instalado con el modelo elegido descargado para usar el chat.
- Micrófono y altavoz para las funciones de voz.
- Cámara y modelo ONNX solo para la función de visión.

El consumo y la velocidad dependen del modelo y el hardware. En Raspberry Pi conviene probar primero con Whisper `tiny` y el modo `BMO_HEADLESS=true`.

## Instalación rápida

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ollama pull qwen2.5:1.5b
python scripts/download_voice.py
python -m src.main
```

Para probar los dispositivos y preparar la cámara:

```powershell
python scripts/configure_devices.py
python scripts/smoke_check.py
```

El archivo `config.json` y las variables `BMO_CAMERA_INDEX`, `BMO_MIC_DEVICE`, `BMO_OUTPUT_DEVICE`, `BMO_HEADLESS`, `BMO_LLM_NUM_PREDICT`, `BMO_WHISPER_MODEL` y `BMO_BRAIN_CONTEXT_HOT_RELOAD` permiten ajustar la ejecución. `Q` cierra la aplicación.

## Organización del proyecto

```text
src/brain/    diálogo, contexto, búsqueda factual y respuestas
src/voice/    reconocimiento de voz y síntesis de voz
src/vision/   detección de rostros y embeddings opcionales
src/memory/   memoria persistente local
src/config/   configuración y dispositivos
scripts/      descarga, diagnóstico y configuración
assets/       recursos visuales
```

Hay guías adicionales para [aprender Python con BMO](docs/GUIA_APRENDIZAJE_PYTHON_Y_BMO.md) y para [adaptarlo a Raspberry Pi 5](GUIA_IMPLEMENTACION_RPI5.md).

## Privacidad y datos

BMO puede guardar nombres, embeddings faciales e historial de conversación en archivos locales bajo `data/`. El repositorio actualmente contiene archivos de esas categorías. No uses información personal o biométrica de otras personas; antes de compartir una copia, revisa y sustituye esos datos por ejemplos ficticios. El buscador factual opcional envía consultas a DuckDuckGo; no introduzcas información confidencial en esas consultas.

## Autoría

© Texon999. Derechos reservados sobre el código original de mi autoría; no se concede aquí una licencia abierta de reutilización. BMO es un proyecto inspirado en un personaje de terceros, y las dependencias, modelos y recursos externos mantienen sus propias licencias y titulares.