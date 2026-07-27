# Interpreting Translation Tool

A real-time speech recognition and translation desktop application built with C# and Raylib. Listens to your voice, transcribes what you say, and instantly translates it between English and Spanish.

## Features

- **Speech-to-text** using Whisper (runs locally on GPU)
- **Bidirectional translation** between English and Spanish
- **Live transcription** — text appears on screen as you speak
- **Clean split view** — original text on top, translated text on the bottom
- **GPU-accelerated** — runs offline on a local GPU (tested on GTX 1060)

## How It Works

1. Launch the application
2. Press **Enter** to start listening — a visual indicator shows recording is active
3. Speak in the current language (English or Spanish)
4. Your words appear in real time: **top half** shows the original text, **bottom half** shows the translation
5. Press **Enter** again to stop listening, switch the input language, and clear the screen
6. Repeat

## Controls

| Key | Action |
|-----|--------|
| Enter | Start/stop listening and swap language |
| Escape | Exit the application |

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | C# (.NET 10) |
| GUI | Raylib (Raylib-cs) |
| Speech Recognition | Whisper (local, GPU) |
| Translation | Offline translation engine |

## Requirements

- .NET 10 SDK
- NVIDIA GPU with CUDA support (6GB+ VRAM recommended)
- Microphone access
