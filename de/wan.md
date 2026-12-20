# Wan 2.2

**Videos aus Text oder einem Bild erzeugen – eines der besten offenen Videomodelle.**

Wan 2.2 erzeugt kurze Videoclips (5 Sekunden, 1280×704). Wir nutzen die 5B-Variante (TI2V) mit der offiziellen ComfyUI-Vorlage: Sie läuft dank automatischer Auslagerung schon ab 8 GB VRAM, mit 24 GB deutlich schneller.
Voraussetzung: ComfyUI ist installiert (siehe ComfyUI im Werkzeugkasten). Ein Clip dauert je nach Grafikkarte etwa 5 bis 30 Minuten.

- **Niveau:** Fortgeschritten
- **Hardware:** NVIDIA-GPU ab 8 GB VRAM, ideal 24 GB (z. B. RTX 3090/4090), 32 GB RAM, ca. 17 GB Speicherplatz
- **Lizenz:** Apache-2.0
- **Links:** [GitHub](https://github.com/Wan-Video/Wan2.2) · [Hugging Face](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B)

## Installation

### Linux

```bash
# Voraussetzung: ComfyUI nach unserer Anleitung installiert (Ordner ~/ki/ComfyUI)
# 1. Die drei Wan-2.2-Modelle laden (zusammen ca. 17 GB):
cd ~/ki/ComfyUI/models
wget -c -P diffusion_models https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors
wget -c -P text_encoders https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors
wget -c -P vae https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/vae/wan2.2_vae.safetensors
# 2. Fertigen Workflow laden:
wget -O ~/ki/wan22-video.json https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_5B_ti2v.json
# 3. ComfyUI starten:
source ~/ki/comfy-env/bin/activate && comfy --workspace ~/ki/ComfyUI launch
# 4. Im Browser http://127.0.0.1:8188 öffnen und die Datei ~/ki/wan22-video.json ins Fenster ziehen.
#    Im Feld "CLIP Text Encode (Positive Prompt)" deinen Prompt eintragen (Englisch klappt am besten),
#    dann oben auf "Run" bzw. "Ausführen" klicken. Das Video landet in ~/ki/ComfyUI/output/video/
```

### macOS

```bash
# Läuft auf Apple Silicon (ab 32 GB Speicher), aber sehr langsam – ein Clip kann über eine Stunde dauern.
# Voraussetzung: ComfyUI nach unserer Terminal-Anleitung installiert (Ordner ~/ki/ComfyUI)
cd ~/ki/ComfyUI/models
curl -L -C - --create-dirs -o diffusion_models/wan2.2_ti2v_5B_fp16.safetensors https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors
curl -L -C - --create-dirs -o text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors
curl -L -C - --create-dirs -o vae/wan2.2_vae.safetensors https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/vae/wan2.2_vae.safetensors
curl -L -o ~/ki/wan22-video.json https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_5B_ti2v.json
source ~/ki/comfy-env/bin/activate && comfy --workspace ~/ki/ComfyUI launch
# Im Browser http://127.0.0.1:8188 die Datei ~/ki/wan22-video.json ins Fenster ziehen, Prompt ändern, "Run" klicken.
```

### Windows

```powershell
# Voraussetzung: ComfyUI Desktop installiert (https://www.comfy.org/download), Standard-Ordner Dokumente\ComfyUI
# 1. In PowerShell die drei Modelle laden (ca. 17 GB):
cd "$([Environment]::GetFolderPath('MyDocuments'))\ComfyUI\models"
curl.exe -L -C - --create-dirs -o diffusion_models\wan2.2_ti2v_5B_fp16.safetensors https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/diffusion_models/wan2.2_ti2v_5B_fp16.safetensors
curl.exe -L -C - --create-dirs -o text_encoders\umt5_xxl_fp8_e4m3fn_scaled.safetensors https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/resolve/main/split_files/text_encoders/umt5_xxl_fp8_e4m3fn_scaled.safetensors
curl.exe -L -C - --create-dirs -o vae\wan2.2_vae.safetensors https://huggingface.co/Comfy-Org/Wan_2.2_ComfyUI_Repackaged/resolve/main/split_files/vae/wan2.2_vae.safetensors
# 2. Fertigen Workflow in den Download-Ordner laden:
curl.exe -L -o "$HOME\Downloads\wan22-video.json" https://raw.githubusercontent.com/Comfy-Org/workflow_templates/main/templates/video_wan2_2_5B_ti2v.json
# 3. ComfyUI starten, die Datei wan22-video.json aus "Downloads" ins Fenster ziehen,
#    im Feld "CLIP Text Encode (Positive Prompt)" deinen Prompt eintragen und auf "Run" bzw. "Ausführen" klicken.
```

Ausführliche Anleitung mit Anwendungen, Tipps und Stolpersteinen: https://tokenstrom.de/werkzeugkasten/wan/

[Zurück zur Liste](../README.de.md)
