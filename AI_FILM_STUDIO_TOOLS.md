# AI Film Studio — 13 Open-Source Tools

A curated toolkit for building an AI-powered film/video production pipeline:
video generation, 3D, automated editing, voice-over and music.

## Installed & tested

| Tool | Version | Use | Repo |
|---|---|---|---|
| FFmpeg | 9.1 | Convert / cut / merge video | https://github.com/FFmpeg/FFmpeg |
| MoviePy | 2.1.2 | Video editing in Python | https://github.com/Zulko/moviepy |
| Manim | 0.22.1 | Code-based animation | https://github.com/ManimCommunity/manim |
| Three.js | r188 | 3D in the browser | https://github.com/mrdoob/three.js |
| HyperFrames | 0.10.65 | HTML video compositions | https://github.com/heygen-com/hyperframes |

## Guide-only (GPU / heavy)

| Tool | Use | Repo | Install |
|---|---|---|---|
| Wan 2.2 | Text/image to video | https://github.com/Wan-Video/Wan2.2 | Clone + `pip install -r requirements.txt` + model weights (NVIDIA GPU) |
| ComfyUI | Visual AI workflows | https://github.com/Comfy-Org/ComfyUI | Clone + `pip install -r requirements.txt` + models |
| Blender MCP | AI-controlled 3D | https://github.com/ahujasid/mcp-for-blender | Install Blender, then addon + MCP server |
| LosslessCut | Lossless trimming (desktop) | https://github.com/mifi/lossless-cut | Installer from Releases |
| WhisperX | Transcription + timestamps | https://github.com/m-bain/whisperX | `pip install whisperx` |
| Fish Speech | AI voice / TTS | https://github.com/fishaudio/fish-speech | Clone + model download (GPU) |
| Chatterbox | Expressive TTS | https://github.com/resemble-ai/chatterbox | `pip install chatterbox-tts` |
| AudioCraft | AI music (MusicGen) | https://github.com/facebookresearch/audiocraft | `pip install audiocraft` (GPU) |

## Pipeline idea

Script → Wan 2.2 / ComfyUI scenes → Three.js / Blender 3D → MoviePy + FFmpeg edit →
Fish Speech / Chatterbox voice → AudioCraft music → WhisperX subtitles.
