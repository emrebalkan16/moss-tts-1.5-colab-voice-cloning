[English](./README.md) · **Türkçe**

# MOSS-TTS 1.5 · Voice Cloning Studio

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/emrebalkan16/moss-tts-1.5-colab-voice-cloning/blob/main/voice_cloning_studio.ipynb)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![API FastAPI](https://img.shields.io/badge/API-FastAPI-087F8C)
![Ağırlıklar BF16](https://img.shields.io/badge/A%C4%9F%C4%B1rl%C4%B1klar-BF16-6750cc)
![Ses WAV / MP3](https://img.shields.io/badge/Ses-WAV%20%2F%20MP3-A43421)

Telefonunuzdan kısa bir ses kaydedin veya dosya yükleyin. Türkçe metninizi yazın, üretilen sesi dinleyin ve WAV ya da MP3 olarak kaydedin. Türkçe web arayüzü Colab GPU’sunda [MOSS-TTS v1.5](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-v1.5) ile çalışır.

<p align="center">
  <img src="./docs/flow-tr.svg" width="280" alt="Mikrofon veya dosya · ngrok · FastAPI · FFmpeg · 24 kHz · MOSS-TTS 1.5 · WAV / MP3">
</p>

> Yalnızca kendi sesinizi veya izinli kayıtları kullanın. Dinleyicilere sesin yapay olduğunu belirtin. Ses ve metin ngrok üzerinden Colab oturumunuza iletilir.

## Hızlı başlangıç

1. Colab düğmesiyle [notebook’u](./voice_cloning_studio.ipynb) açın. BF16 destekli bir NVIDIA GPU seçin. Model ağırlıkları tek başına yaklaşık 17 GB yer kaplar. Kodlayıcı ve üretim için ek GPU belleği gerekir.
2. Colab Secrets bölümünde aşağıdaki değerleri ekleyip notebook erişimini açın.

| Anahtar | Değer |
| --- | --- |
| NGROK_TOKEN | [ngrok erişim anahtarı](https://dashboard.ngrok.com/get-started/your-authtoken) |
| VOICE_PASSWORD | En az 12 karakterlik giriş parolası |
| VOICE_USERNAME | İsteğe bağlı kullanıcı adı. Varsayılan değer admin. |
| VOICE_API_KEY | Web arayüzünde isteğe bağlı. API istemcileri için en az 32 karakterlik rastgele anahtar belirleyin. |

3. STOP kapalıyken **Tümünü çalıştır** seçeneğini kullanın. 7. adım yapay sesle klonlama akışını sınar. 8. adım HTTPS tünelini açıp QR kodunu gösterir. Oturumu açık tutun.
4. QR kodunu tarayın, giriş yapın ve sessiz bir ortamda 10–20 saniye konuşun. İzni onaylayın, metni girip dosya biçimini seçin. Sayfadan ayrılmadan sonucu kaydedin.

## Oturumu yönetme

Test dahil oturum sayaçlarını görmek için `studio_status()` çalıştırın. Tüneli ve sunucuyu kapatmak için `stop_studio()` çağırın veya `STOP = True` yapıp yalnızca 10. adımı çalıştırın. Yeniden başlatmak için 6–9. adımları kullanın. Tümünü çalıştırmadan önce STOP değerini False yapın. Notebook’u paylaşmadan önce ses ve QR kodu dahil çıktıları temizleyin.

## API

Bilgisayarınızda [.env.example](.env.example) dosyasını .env olarak kopyalayın. Sonunda eğik çizgi olmayan HTTPS adresini ve Colab’da belirlediğiniz API anahtarını girin. `requests` ve `python-dotenv` kurun. Örnekte kullanma izniniz bulunan reference.wav dosyası gerekir.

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

## Sınırlar ve sorun giderme

- Referans ses 3–60 saniye olmalıdır. Toplam istek en fazla 12 MiB, metin 1–450 karakter olabilir.
- Tek GPU çalışanı aynı anda bir iş üretir. Bekleyen ve çalışan toplam iş sayısı 12 ile sınırlıdır. Tarayıcı oturumu veya ortak API anahtarı başına bir iş kabul edilir. HTTP 429 alırsanız iş bittikten sonra tekrar deneyin.
- Sonuçlar yaklaşık beş dakika boyunca bir kez indirilebilir. En fazla 32 tamamlanmış iş saklanır. Tarayıcı sonucu otomatik alır. MP3 için `fmt=mp3` kullanın. Oturum sayaçları için kimlik doğrulamalı `GET /v1/stats` isteği gönderin.
- Başlatma başarısız olursa boş GPU belleğini ve başlangıç günlüğünü kontrol edin. Notebook, Hugging Face üzerindeki sabit sürümlerden model ve kodlayıcı kodu çalıştırır. Başlatmadan önce 4. adımı inceleyin.
