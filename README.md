
# Local LLM Stack: Open WebUI + LiteLLM + Ollama


This repository provides a local development environment for running Large Language Models (LLMs) with a modern chat UI (Open WebUI), model aggregation (LiteLLM), and Ollama as a model provider. All data is stored in `./data/` under your project root.

**Project Philosophy:**

- LiteLLM is used only as a stateless proxy—no admin UI or backend is set up.
- The project aims to be as stateless as possible. State is only used for storing Ollama models and conversation history in Open WebUI.


---

## 1. Prerequisites & Installation

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose installed
- Sufficient disk space for model downloads

Clone this repository:

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

---

## 2. Run the Setup (No Models Yet)

Start the stack (this will launch the containers, but no models are installed yet):

```bash
docker compose up -d
```


Access Open WebUI at [http://localhost:8080](http://localhost:8080)

---

## 3. Adding Models

Models can be added via Ollama or other providers supported by LiteLLM.

### 3.1 Ollama: Add Models via CLI

To install a model in Ollama (`mistral`, `deepseek-r1`, etc.):

```bash
docker compose exec ollama ollama pull deepseek-r1
```

Replace `deepseek-r1` with any supported model name. Download times will vary depending on model size and your internet connection.

For a list of available models, see the [Ollama Model Library](https://ollama.com/library).

### 3.2 Other Models: Add via LiteLLM

LiteLLM supports many providers and models. To add other models, see the official LiteLLM providers guide:

- [LiteLLM Providers Documentation](https://docs.litellm.ai/docs/providers)

Configure your models in `litellm-config.yaml` as needed.

---


## 4. Setup LiteLLM and Open WebUI

In Open WebUI, go to:

`Settings` -> `Connections` -> `+` (add connection)

Set the URL to:

```
http://localhost:4000
```

save an refresh.

---

## Data Persistence

All service data is stored in `./data/`:
- `./data/open-webui` — Open WebUI chat history and state
- `./data/ollama` — Ollama models and cache

---

## Stopping and Cleaning Up

To stop the stack:

```bash
docker compose down
```

---

## Troubleshooting

- Check containers:
  ```bash
  docker compose ps
  ```
- View logs:
  ```bash
  docker logs <service-name>
  ```

---

## References

- [Open WebUI Documentation](https://docs.openwebui.com/)
- [Ollama Documentation](https://ollama.com/)
- [LiteLLM Documentation](https://lightllm-en.readthedocs.io/en/latest/)

---

**Note:** This setup is for local development and experimentation. For production, review security, resource, and scaling requirements.
