# live_trans

Live translation project, starting with Norwegian speech-to-text using TensorFlow.

## Setup

Requires Python 3.11 (TensorFlow supports Python 3.9–3.12).

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Dependencies

- `tensorflow`: model training and inference
- `numpy`: array handling
- `sounddevice`: live microphone input
- `soundfile`: reading and writing audio files

Note: on native Windows, TensorFlow runs on the CPU only. GPU support needs WSL2.

## Status

Empty scaffold. No code yet.
