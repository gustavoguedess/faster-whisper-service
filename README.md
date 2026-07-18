# ASR Whisper (pt-BR) — como chamar o endpoint

Serviço de transcrição de áudio para texto usando
[`onerahmet/openai-whisper-asr-webservice`](https://github.com/ahmetoner/whisper-asr-webservice)
com engine `faster_whisper`. Subido via `docker-compose.yaml`.

## Endpoint

```
POST http://<IP_DO_SERVIDOR>:9000/asr
```

Envio do áudio via **multipart/form-data**, no campo `audio_file`.

### Parâmetros (query string) úteis para pt-BR

| Parâmetro  | Valor          | O que faz                                               |
|------------|----------------|---------------------------------------------------------|
| `task`     | `transcribe`   | Transcreve (não traduz). Use sempre isso.               |
| `language` | `pt`           | Força português — evita autodetecção errada.            |
| `output`   | `txt` / `json` | Formato da resposta (`txt` = só o texto puro).          |
| `encode`   | `true`         | Deixa o serviço reencodar o áudio (padrão, mais seguro).|

Fixar `language=pt` é o que mais melhora precisão em áudios curtos.

## Exemplo em Python

```python
import requests

URL = "http://192.168.0.10:9000/asr"   # troque pelo IP do servidor

params = {
    "task": "transcribe",
    "language": "pt",
    "output": "txt",
}

with open("audio.wav", "rb") as f:
    files = {"audio_file": ("audio.wav", f, "audio/wav")}
    resp = requests.post(URL, params=params, files=files, timeout=60)

resp.raise_for_status()
texto = resp.text.strip()
print(texto)
```

Se preferir resposta estruturada, use `output=json`:

```python
params["output"] = "json"
data = resp.json()
print(data["text"])          # texto completo
# data["segments"] traz trechos com tempos, se precisar
```

## Formatos de áudio

Aceita os formatos comuns (`wav`, `mp3`, `m4a`, `ogg`, `flac` …) porque usa
`ffmpeg` internamente. Para áudios curtos, o ideal é **WAV 16 kHz mono**, que é
o que o Whisper usa internamente:

```bash
ffmpeg -i entrada.m4a -ar 16000 -ac 1 audio.wav
```

## Teste rápido via curl

```bash
curl -F "audio_file=@audio.wav" \
  "http://192.168.0.10:9000/asr?task=transcribe&language=pt&output=txt"
```

## Extra: detectar idioma

```
POST http://<IP>:9000/detect-language
```

Mesmo envio de `audio_file`; retorna o idioma detectado. Como você já sabe que é
pt-BR, pode ignorar e ir direto no `/asr` com `language=pt`.

## Observação sobre o modelo

O `docker-compose.yaml` está configurado com `ASR_MODEL=small` e
`ASR_MODEL_COMPUTE_TYPE=int8`, o melhor equilíbrio para pt-BR rodando em **CPU**
(o `faster_whisper` é otimizado justamente pra isso):

- **`small`** — bem mais preciso que `base` em nomes/termos, ainda leve o
  suficiente para áudios curtos em CPU.
- **`int8`** — quantização que deixa o modelo mais rápido e leve, com perda de
  qualidade normalmente desprezível. Se notar erros em termos importantes,
  troque por `int8_float32` (mais qualidade, quase a mesma velocidade).

Como a qualidade depende da CPU e não da RAM, ter bastante memória serve para
rodar **várias réplicas** e atender mais áudios simultâneos, não para acelerar
uma transcrição isolada.

Ao aplicar mudanças de modelo, recrie o container:

```bash
docker compose up -d --force-recreate
```

> Na primeira subida com um modelo novo, ele é baixado e fica cacheado no volume
> `whisper-model-cache` — só acontece uma vez.

## Referências

- [Documentação oficial do whisper-asr-webservice](https://github.com/ahmetoner/whisper-asr-webservice)
  — imagem, variáveis de ambiente e endpoints.
- [Whisper ASR Guide (Vast.ai)](https://docs.vast.ai/whisper-asr-guide)
  — guia de uso da mesma imagem, com exemplos dos endpoints `/asr` e
  `/detect-language` e interface Swagger para testes.
