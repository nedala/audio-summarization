Audio Summarization — speaker diarization + transcription + summarization

Overview
- Small pipeline that performs speaker diarization, per-speaker transcription, and structured summarization of audio recordings. The notebook `SpeakerTranscribe.ipynb` runs diarization (NeMo) and Whisper transcription. The notebook `SummarizeTranscript.ipynb` demonstrates analyzing the transcript with an LLM.

Key features
- Diarization using NVIDIA NeMo NeuralDiarizer (configurable via `config/diar_infer_telephonic.yaml`).
- Per-segment transcription using OpenAI Whisper.
- A summarization notebook that converts a transcript CSV into a structured summary via an LLM (example uses a Bedrock client).

Repository layout
- `SpeakerTranscribe.ipynb` — diarize and transcribe pipeline (NeMo + Whisper).
- `SummarizeTranscript.ipynb` — example LLM-based analysis of the transcript CSV.
- `config/` — example diarization config (`diar_infer_telephonic.yaml`).
- `teresa_output/`, `output/`, `vad_outputs/` — example outputs and intermediate files (may contain large artifacts).
- `requirements.txt` — Python dependencies used by the notebooks.

Requirements and setup
- Python 3.9+ recommended. GPU with CUDA is strongly recommended for NeMo and Whisper model performance.
- Install dependencies:

  pip install -r requirements.txt

- Install system tools the notebooks use (example):

  sudo apt update && sudo apt install -y ffmpeg

Notes on models and credentials
- Large pretrained models (NeMo, Whisper, transformers) are downloaded at runtime and can occupy significant disk space. Ensure you have sufficient storage and bandwidth.
- The summarization example uses a Bedrock-style client. Provide appropriate credentials or replace the LLM calls with your preferred API.

Quick usage
1. Prepare an input audio file (mono WAV recommended). Optionally convert video -> audio using `SpeakerTranscribe.ipynb` helper cells.
2. Run `SpeakerTranscribe.ipynb`: it creates a diarization manifest, runs NeMo diarizer, then transcribes segments with Whisper and writes a CSV.
3. Run `SummarizeTranscript.ipynb` (edit the LLM client and input path as needed) to produce a structured summary from the CSV.

Configuration
- Edit `config/diar_infer_telephonic.yaml` parameters for different domains or model choices (VAD, embedding model, clustering, ASR settings).

Privacy & licensing
- This repository contains example code and notebooks. Be careful with audio that contains private or regulated data. Remove credentials from the environment before publishing.

If you want help
- I can: trim or rework the notebooks into runnable scripts, add a minimal CLI, or prepare a small demo README with sample commands.
