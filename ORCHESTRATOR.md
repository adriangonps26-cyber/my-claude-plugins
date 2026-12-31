# ORCHESTRATOR — 8GB RAM Video Production Pipeline

## Core Rules (Windows / 8GB RAM)
- **Sequential Execution Only:** Never run heavy browser automation (`flow-mcp`), screen capture (`openscreen`), WebGL/3D editors (`pascal-editor`, `graphite`), or headless rendering (`blender-anything`) concurrently.
- **Zero-Reencode First:** Use `ffmpeg` with `-c copy` whenever codecs, FPS, and resolutions match. Cap transcodes with `-threads 2` and `-max_muxing_queue_size 512`.
- **Offload Heavy Compute:** Route LLM planning and vision QA through `omniroute-cheaper-inference` instead of loading large local weights.
- **Workspace Isolation:** Keep all raw assets, intermediates, QA frames, and exports inside `workspace_media/<project_slug>/`.

## Pipeline Stages
- **Stage 0 (Routing):** `omniroute-cheaper-inference`
- **Stage 1 (Analysis & Planning):** `teardown`, `video-shotcraft-dsh`
- **Stage 2–3 (Generation & Motion):** `flow-mcp`, `comfyui`, `open-generative-ai`, `open-higgsfield`, `ace-music-v1-flash`, `rgbmocap`, `humanoit`, `pascal-editor`, `blender-anything`, `motion-skills`, `quickdraw`, `stickman-video-director`, `graphite`, `openscreen`
- **Stage 4–6 (Cuts & Editing):** `pyscenedetect`, `herk-edit-kit`, `ffmpeg`
- **Stage 7–8 (QA & Polish):** `claude-video-vision`, `impeccable`, `ffmpeg`
