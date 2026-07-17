# Raspberry Pi Image Recognition

Run local image recognition on a Raspberry Pi using **Ollama** vision models and **Open WebUI**. Upload a photo in the browser, ask what is in it, and get answers entirely on-device — no cloud API required.

## What this project does

This project sets up a self-hosted stack for multimodal AI on Raspberry Pi:

1. **Ollama** runs lightweight language and vision models locally.
2. **Open WebUI** provides a chat interface where you can attach images and talk to those models.
3. Sample images in `images/` let you test recognition right away.

Typical use cases: identify objects in photos, describe scenes, answer questions about an image, or experiment with on-device AI without sending data off the Pi.

## Stack

| Component   | Role                                      |
|------------|--------------------------------------------|
| Raspberry Pi OS | Host environment                      |
| [Ollama](https://ollama.com/) | Local model runtime                |
| [Open WebUI](https://github.com/open-webui/open-webui) | Browser chat UI for Ollama |
| Docker     | Optional containerized deployment          |

### Models used

See `installed_models.txt` for the models that were pulled during development:

| Model              | Size   | Purpose                          |
|--------------------|--------|----------------------------------|
| `llava:latest`     | ~4.7 GB | Image understanding / vision     |
| `tinyllama:latest` | ~637 MB | Small text model for light chat  |

**LLaVA** is the model to use for image recognition. Prefer smaller variants (for example `llava:7b`) if memory or disk is tight on your Pi.

## Project layout

```
.
├── images/                     # Sample photos for testing recognition
├── open-webui/                 # Open WebUI source (optional local install)
├── scripts/                    # Helper scripts and Docker Compose files
├── installed_models.txt        # Models installed on the Pi
└── project_commands_history.txt # Setup command history from the Pi
```

## Requirements

- Raspberry Pi (4 or 5 recommended; more RAM helps with vision models)
- Raspberry Pi OS (64-bit preferred)
- Internet access for the initial install and model downloads
- Enough free disk for models (plan for several GB)
- Optional: Docker, if you want the containerized path

## Quick start

### 1. Install Ollama

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Start the server if it is not already running:

```bash
ollama serve
```

### 2. Pull a vision model

```bash
ollama pull llava
```

Optional small text model:

```bash
ollama pull tinyllama
```

Check installed models:

```bash
ollama list
```

### 3. Run Open WebUI with Docker

From a machine with Docker available:

```bash
sudo docker run -d \
  -p 3000:8080 \
  -v ollama:/root/.ollama \
  -v open-webui:/app/backend/data \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:ollama
```

Or, if Ollama is already installed on the host and you only need the UI:

```bash
sudo docker run -d \
  -p 3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  -e OLLAMA_BASE_URL=http://host.docker.internal:11434 \
  --name open-webui \
  --restart always \
  ghcr.io/open-webui/open-webui:main
```

Open the UI in a browser:

```text
http://<raspberry-pi-ip>:3000
```

On the Pi itself you can use `http://localhost:3000`.

### 4. Try image recognition

1. Create an account in Open WebUI (first user becomes admin).
2. Select the **llava** model.
3. Attach an image from `images/` (or take a new photo).
4. Ask something like: *“What is in this image?”* or *“Describe this photo.”*

## Helper scripts

The `scripts/` folder includes convenience wrappers around Open WebUI / Ollama Docker workflows:

| Script                     | Purpose                                      |
|---------------------------|----------------------------------------------|
| `run.sh`                  | Build and run the Open WebUI container       |
| `run-compose.sh`          | Start via Docker Compose                     |
| `run-ollama-docker.sh`    | Run Ollama in Docker                         |
| `update_ollama_models.sh` | Refresh models inside the Ollama container   |
| `docker-compose.yaml`     | Compose definition for Ollama + Open WebUI   |

Example:

```bash
cd scripts
chmod +x run.sh run-compose.sh
./run-compose.sh
```

## Sample images

The `images/` directory includes test photos (cats, dogs, screenshots, and other scenes) you can upload in Open WebUI to verify that vision inference is working.

## Tips for Raspberry Pi

- Use a **64-bit** OS and prefer smaller models when possible.
- Vision models are memory-heavy; close unused apps while running LLaVA.
- First replies can be slow while the model loads into memory; later prompts in the same session are usually faster.
- Keep the Pi well ventilated; sustained inference can warm the board.
- If Docker cannot reach a host-installed Ollama instance, try `--network=host` or set `OLLAMA_BASE_URL` to the Pi’s LAN IP.

## Troubleshooting

**Open WebUI cannot connect to Ollama**

- Confirm Ollama is running: `ollama list`
- If Ollama is on the host and Open WebUI is in Docker, use `host.docker.internal` or host networking (see Quick start).

**Out of memory / model fails to load**

- Switch to a smaller model or free RAM.
- Avoid running multiple large models at once.

**Docker permission errors**

```bash
sudo usermod -aG docker $USER
# log out and back in, then retry
```

**Port already in use**

- Change the host port mapping, for example `-p 3001:8080`.

More command examples from the original Pi setup are in `project_commands_history.txt`.

## Credits

- [Ollama](https://ollama.com/)
- [Open WebUI](https://github.com/open-webui/open-webui)
- Vision model: [LLaVA](https://ollama.com/library/llava)

## License

Open WebUI is included under its own license (see `open-webui/LICENSE`). Project-specific notes and assets in this repository are provided for educational / personal use unless otherwise stated.
