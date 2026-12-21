**English** · [Türkçe](./README.tr.md)

# MOSS-TTS 1.5 · Voice Cloning Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/moss-tts-1.5-colab-voice-cloning/blob/main/voice_cloning_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![API FastAPI](https://img.shields.io/badge/API-FastAPI-087F8C)
![Weights BF16](https://img.shields.io/badge/Weights-BF16-6750cc)
![Audio WAV / MP3](https://img.shields.io/badge/Audio-WAV%20%2F%20MP3-A43421)

Record a short voice sample on your phone or upload a file. Type a Turkish sentence, listen to the synthetic voice and save it as WAV or MP3. The Turkish web interface runs on your Colab GPU with [MOSS-TTS v1.5](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5).

<p align="center">
  <img src="./docs/flow-en.svg" width="280" alt="Microphone or file · ngrok · FastAPI · FFmpeg · 24 kHz · MOSS-TTS 1.5 · WAV / MP3">
</p>

> Use only your own voice or a recording you have permission to use. Tell listeners that the audio is synthetic. Audio and text travel through ngrok to your Colab runtime.

## Quick start

1. [Open the notebook](./voice_cloning_studio.ipynb) with the Colab badge. Choose a BF16-capable NVIDIA GPU. The model weights alone require about 17 GB. Allow additional VRAM for the codec and generation.
2. Add the following Colab Secrets and grant notebook access.

| Secret | Value |
| --- | --- |
| NGROK_TOKEN | [ngrok authtoken](https://dashboard.ngrok.com/get-started/your-authtoken) |
| VOICE_PASSWORD | Login password, at least 12 characters |
| VOICE_USERNAME | Optional login name, defaults to admin |
| VOICE_API_KEY | Optional for the web app. Set a random key of at least 32 characters for API clients. |

3. Select **Run all** with STOP disabled. Step 7 tests the cloning path using synthetic speech. Step 8 opens HTTPS and displays a QR code. Keep the runtime connected.
4. Scan the code, sign in and record 10–20 seconds in a quiet room. Confirm permission, enter your text and choose a format. Save the result before leaving the page.

## Session controls

Run `studio_status()` to see session totals including the test job. To close the tunnel and server, run `stop_studio()` or set `STOP = True` and run only step 10. Restart with steps 6–9. Reset STOP before Run all. Clear outputs including audio and the QR code before sharing the notebook.

## API

Copy [.env.example](.env.example) to .env on your computer and set the public URL without a trailing slash and the same API key as in Colab. Install `requests` and `python-dotenv`. The example assumes you have permission to use reference.wav.

```python
import os, time, requests
from pathlib import Path
from dotenv import load_dotenv

load_dotenv(".env")
base = os.environ["VOICE_BASE_URL"].rstrip("/")
headers = {"Authorization": "Bearer " + os.environ["VOICE_API_KEY"],
           "ngrok-skip-browser-warning": "1"}
with open("reference.wav", "rb") as source:
    r = requests.post(base + "/v1/audio/clone", headers=headers,
        files={"audio": source}, timeout=60,
        data={"text": "Merhaba, bu bir yapay ses örneğidir.", "consent": "yes"})
r.raise_for_status()
job = base + "/v1/jobs/" + r.json()["id"]
for _ in range(300):
    time.sleep(2)
    r = requests.get(job, headers=headers, timeout=15)
    r.raise_for_status()
    state = r.json()
    if state["state"] == "error":
        raise RuntimeError(state["message"])
    if state["state"] == "done":
        break
else:
    raise TimeoutError(job)
r = requests.get(job, headers=headers, timeout=60,
                 params={"download": "true", "fmt": "wav"})
r.raise_for_status()
Path("output.wav").write_bytes(r.content)
```

## Limits and troubleshooting

- Reference length is 3–60 seconds. The multipart request must fit in 12 MiB. Text length is 1–450 characters.
- One GPU worker handles up to 12 active or queued jobs. Each browser session or shared API key can have one outstanding job. Retry after completion if you receive HTTP 429.
- Results are available once for about five minutes, subject to a 32-result limit. The browser fetches the result automatically. Use `fmt=mp3` for MP3. Authenticated clients can read `GET /v1/stats`.
- If startup fails, check free VRAM and the startup log. The notebook runs model and codec code from pinned Hugging Face revisions. Review step 4 before running.
