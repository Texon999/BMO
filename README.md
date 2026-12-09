# BMO

![BMO running in its desktop window](assets/bmo-running.png)

*BMO running locally in its desktop window.*

BMO is a personal Python project inspired by the character. It is a local voice assistant that brings together speech recognition, a locally hosted language model, speech synthesis, and optional camera-based vision.

## What it can do

- Transcribe microphone input with faster-whisper.
- Generate responses with Ollama and a locally installed model (the configured default is `qwen2.5:1.5b`).
- Speak responses in Spanish with Piper TTS.
- Optionally detect faces with OpenCV and create embeddings with ONNX Runtime when a face model is configured.
- Keep conversation context and settings on the local machine.
- Optionally search the web for factual information. This feature needs an internet connection and sends the search query to DuckDuckGo.
- Run with a graphical window or in headless mode for device and service experiments.

## Technology stack

| Component | Technology | Declared version |
| --- | --- | --- |
| Language | Python | Project runtime; see your Python installation |
| Local model runtime | Ollama | Python client `>=0.3.0` |
| Speech recognition | faster-whisper | `>=1.0.0` |
| Speech synthesis | Piper TTS | `>=1.2.0` |
| Computer vision | OpenCV | `>=4.8.0` |
| Face embedding runtime | ONNX Runtime | `>=1.17.0` |
| Numerical processing | NumPy | `>=1.24.0` |
| Audio input/output | sounddevice, soundfile | `>=0.4.6`, `>=0.12.1` |
| Image handling | Pillow | `>=10.0.0` |

These are minimum versions declared in `requirements.txt`, not a claim that every environment runs the same resolved versions. Features depend on the installed model files and connected devices.

## Requirements

- Python and the packages listed in `requirements.txt`.
- Ollama with the selected language model downloaded to use conversation.
- A microphone and speaker for voice interaction.
- A camera and configured ONNX model only if you want to try vision features.

## Quick start (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
ollama pull qwen2.5:1.5b
python scripts/download_voice.py
python -m src.main
```

To configure devices and check the setup:

```powershell
python scripts/configure_devices.py
python scripts/smoke_check.py
```

The program reads `config.json` and supports environment settings for camera, microphone, audio output, headless mode, Whisper model selection, and context reload. Press `Q` to close the graphical application.

## Project layout

```text
src/brain/    conversation, context, factual search, and responses
src/voice/    speech recognition and synthesis
src/vision/   face detection and optional embeddings
src/memory/   local persistent memory
src/config/   settings and device configuration
scripts/      downloads, diagnostics, and setup
assets/       visual resources
```

Additional guides cover [learning Python with BMO](docs/GUIA_APRENDIZAJE_PYTHON_Y_BMO.md) and [running BMO on Raspberry Pi 5](GUIA_IMPLEMENTACION_RPI5.md).

## Privacy

BMO can store names, face embeddings, and conversation history in local files under `data/`. The repository currently contains files in these categories. Review and replace personal or biometric information with fictional examples before sharing a copy. Do not use other people's biometric data without permission. Optional web search sends queries to DuckDuckGo; do not include confidential information in those queries.

## Authorship and third-party work

Copyright applies to my original code; this README does not grant an open-source license to reuse or redistribute it. BMO is inspired by a third-party character. Dependencies, models, and external assets retain their own licenses and respective rights holders.