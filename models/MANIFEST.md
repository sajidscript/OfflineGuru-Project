# Offline model manifest

Generated: 2026-11-25 06:28:26
Host: PRETTY_NAME="Ubuntu 24.04.5 LTS"

These files are the complete set of AI assets required offline.
Copy the whole `models/` directory to the target laptop to deploy.

| Asset | Location | Size (MB) | License |
|---|---|---|---|
| faster-whisper tiny | `models/whisper-tiny/` | 78 | MIT |
| faster-whisper base | `models/whisper-base/` | 148 | MIT |
| faster-whisper small | `models/whisper-small/` | 486 | MIT |
| Marian EN→BN (CT2 int8) | `models/marian-en-bn-ct2/` | 83 | Apache-2.0 |
| whisper-base-bengali (CT2 int8) | `models/whisper-base-bn-ct2/` | 80 | not declared - vet before redistribution |
| Piper bn_BD voice | `models/piper/` | 140 | MIT runtime / see card |

## Provenance

- **faster-whisper (Systran)** — MIT (runtime); Whisper weights MIT
- **opus-mt-en-to-bn (shhossain)** — Apache-2.0
- **piper-voices bn_BD-google-medium** — MIT runtime; voice from Google Bengali dataset (see MODEL_CARD)
- **whisper-base-bengali (Faiza07)** — NOT DECLARED on the model card - vet before redistribution

## Offline check

```bash
HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 \
  .venv/bin/python scripts/verify_offline.py
```
