# Local LLM Stack: Open WebUI + LightLLM + Ollama

This setup provides a local development environment for running LLMs with a modern UI, model aggregation, and Ollama as a provider. All data is stored in `./data/` under your project root.

## Architecture

- **Open WebUI**: Frontend chat UI, persists history and state.
- **LightLLM**: LLM aggregator/proxy. Proxies requests to Ollama (and, in the next step, Azure OpenAI).
- **Ollama**: LLM provider, serving models such as `deepseek-r1`.

```
[User] → [Open WebUI] → [LightLLM] → [Ollama]
```

## Prerequisites
- [Docker](https://docs.docker.com/get-docker/) and Docker Compose installed
- Sufficient disk space for model downloads

## Quick Start

1. **Clone this repository** (if you haven't already):
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```

2. **Start the stack:**
   ```bash
   docker compose up -d
   ```

3. **Install a model in Ollama (e.g., deepseek-r1):**
   Open a new terminal and run:
   ```bash
   docker exec -it ollama ollama pull deepseek-r1
   ```
   This may take several minutes.

4. **Access Open WebUI:**
   - Visit [http://open-webui.local-lab](http://open-webui.local-lab) in your browser.
   - If you have not already, add the following line to your `/etc/hosts` file to enable this hostname:
     
     ```
     127.0.0.1       open-webui.local-lab
     ```
   - Log in and start chatting! Your chat history and state are persisted in `./data/open-webui`.

## How to Download Models

To download models for use with Ollama, use the following command (replace the model name as needed):

```bash
docker compose exec ollama ollama pull <model-name>
```

For example, to download the `deepseek-r1:8b` model:

```bash
docker compose exec ollama ollama pull deepseek-r1:8b
```

This command will pull the specified model into the Ollama service container. Download times will vary depending on model size and your internet connection.

## Data Persistence
- All service data is stored in `./data/`:
  - `./data/open-webui` — Open WebUI chat history and state
  - `./data/ollama` — Ollama models and cache
  - `./data/lightllm` — LightLLM state (if used)

## Stopping and Cleaning Up
To stop the stack:
```bash
docker compose down
```

## Next Steps
- **Azure OpenAI Proxy:**
  - In the next step, LightLLM can be configured to also proxy Azure OpenAI models. (See LightLLM and Azure OpenAI docs for details.)

## Troubleshooting
- If you encounter issues, ensure all containers are running:
  ```bash
  docker compose ps
  ```
- For logs:
  ```bash
  docker logs <service-name>
  ```

## References
- [Open WebUI Documentation](https://docs.openwebui.com/)
- [Ollama Documentation](https://ollama.com/)
- [LightLLM Documentation](https://lightllm-en.readthedocs.io/en/latest/)

---

**Note:** This setup is for local development and experimentation. For production, review security, resource, and scaling requirements.
