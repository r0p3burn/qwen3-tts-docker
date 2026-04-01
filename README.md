# Qwen3 TTS FastAPI Docker Image

Prebuilt Docker image for running Qwen3 Text-to-Speech with a FastAPI server. Clone from https://github.com/groxaxo/Qwen3-TTS-Openai-Fastapi

## Features

* GPU support (CUDA)
* FastAPI REST API
* Ready-to-run container
* No setup required

---

## Usage

### Run container

```bash
docker run -d -p 8880:8880 ghcr.io/r0p3burn/qwen3-tts:1.0.0
```

### Health check

```bash
curl http://localhost:8880/health
```

---

## API Example

```bash
curl -X POST http://localhost:8880/tts \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello world"}'
```

---

## Requirements

* Docker
* Recommended: NVIDIA GPU + CUDA
* Minimum: 16GB RAM

---

## Notes

* Large image (~23GB)
* First start may take time
* Designed for server environments

---

## Source

Based on:
https://github.com/groxaxo/Qwen3-TTS-Openai-Fastapi
