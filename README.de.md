# Awesome Local AI: KI-Tools für den eigenen Rechner

[English version](README.md)

Eine kuratierte Liste von 79 KI-Tools, die auf deinem eigenen Rechner laufen, jeweils mit Installationsbefehlen für Linux, macOS und Windows zum Kopieren.

Chat, Coding, Bilder, Video, Sprache und Musik. Alles hier ist kostenlos nutzbar und läuft lokal; das meiste ist Open Source, die Lizenzspalte zeigt, was was ist. Zu jedem Tool gibt es eine Seite mit Kurzbeschreibung, Hardwarebedarf und den Befehlen zum Starten. Gepflegt wird die Liste von [Tokenstrom](https://tokenstrom.de). Dort hat jedes Tool zusätzlich eine längere Anleitung mit Anwendungen, Tipps und typischen Stolpersteinen.

## Inhalt

- [Chat & Assistent](#chat--assistent) (33)
- [Coding](#coding) (6)
- [Bilder erzeugen](#bilder-erzeugen) (5)
- [Bilder bearbeiten](#bilder-bearbeiten) (4)
- [Video](#video) (7)
- [Text zu Sprache](#text-zu-sprache) (6)
- [Sprache zu Text](#sprache-zu-text) (11)
- [Musik](#musik) (3)
- [Dokumente](#dokumente) (4)
- [Ohne Installation ausprobieren](#ohne-installation-ausprobieren)

**Neu dabei:** [llmfit](de/llmfit.md) (seit 2027-01-02), [goose](de/goose.md) (seit 2027-01-01), [VoxCPM2](de/voxcpm.md) (seit 2027-01-01), [Ultimate Music Studio (YuE2 Studio)](de/yue2-studio.md) (seit 2026-12-31), [Koharu](de/koharu.md) (seit 2026-12-31), [Invoke (InvokeAI)](de/invoke.md) (seit 2026-12-25)

## Chat & Assistent

Lokale Sprachmodelle – dein eigener ChatGPT, ohne dass Daten das Haus verlassen.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Ollama](de/ollama.md) | Der einfachste Weg, KI-Modelle wie Gemma, Qwen oder Llama lokal zu nutzen. | Einsteiger | CPU geht, besser GPU. 8 GB VRAM: gemma4:e4b · 16–24 GB: qwen3.5:27b | MIT |
| [Open WebUI](de/open-webui.md) | Eine Oberfläche wie ChatGPT – aber für deine lokalen Modelle. | Einsteiger | wie Ollama | Open WebUI License (BSD-3 mit Branding-Klausel) |
| [Jan](de/jan.md) | Dein eigenes ChatGPT als App – Modelle per Klick laden, alles bleibt offline. | Einsteiger | 8 GB RAM für kleine Modelle (3B), 16 GB für 7–8B · NVIDIA-, AMD- und Apple-Grafik werden genutzt | Apache-2.0 |
| [KoboldCpp](de/koboldcpp.md) | Eine einzelne Datei starten und lokal chatten – inklusive Bild-, Sprach- und Musikfunktionen. | Etwas Erfahrung | CPU reicht · GPU beschleunigt deutlich · Apple Silicon unterstützt | AGPL-3.0 |
| [Project NOMAD](de/project-nomad.md) | Dein Offline-Server mit Wikipedia, Karten und lokalem KI-Assistenten – läuft auch ganz ohne Internet. | Etwas Erfahrung | Ohne KI: 4 GB RAM, 5–10 GB Speicher · mit KI-Assistent ab ca. 25 GB Speicher · empfohlen: 32 GB RAM und eine GPU wie die RTX 3060 | Apache-2.0 |
| [Hob](de/hob.md) | Desktop-App für lokale KI: wählt selbst das passende Modell, chattet offline und arbeitet mit PDFs und Dateien. | Einsteiger | ab 8 GB RAM (16 GB empfohlen, 32 GB+ für die besten Modelle) · 10–25 GB freier Speicher · Mac nur mit Apple-Chip | MIT |
| [Unsloth Studio](de/unsloth-studio.md) | Lokale Oberfläche, mit der du Sprachmodelle nicht nur ausführst, sondern auch mit eigenen Daten nachtrainierst | Etwas Erfahrung | Zum Chatten reicht die CPU (GGUF-Modus) · fürs Training eine GPU (NVIDIA, AMD oder Intel) | AGPL-3.0 (Studio-Oberfläche), Apache 2.0 (Unsloth-Kern) |
| [LM Studio](de/lm-studio.md) | Desktop-App für lokale Sprachmodelle: Modell suchen, laden und sofort offline chatten, ganz ohne Terminal. | Einsteiger | 16 GB RAM empfohlen · Windows x64 mit AVX2 oder ARM, GPU ab 4 GB VRAM empfohlen · Mac nur Apple Silicon (M1 oder neuer) ab macOS 14 · Linux x64/ARM64 als AppImage | Proprietär, aber kostenlos nutzbar (Nutzungsbedingungen von LM Studio) |
| [OpenClaw](de/openclaw.md) | Persönlicher KI-Agent auf deinem Rechner, den du per Chat-App steuerst und der Aufgaben für dich erledigt | Etwas Erfahrung | CPU reicht mit Cloud-Modell (eigener API-Schlüssel) · für lokale Modelle über Ollama GPU empfohlen | MIT |
| [Local Deep Research](de/local-deep-research.md) | Deine eigene „Deep Research“-KI: durchsucht Web und Dokumente und schreibt Berichte mit Quellen – lokal. | Etwas Erfahrung | CPU reicht (langsam) · GPU ab 12–16 GB VRAM für Modelle wie gpt-oss:20b empfohlen | MIT |
| [TextGen (ehemals text-generation-webui)](de/textgen.md) | Desktop-App für lokale Sprachmodelle: entpacken, doppelklicken, chatten, ohne Installation und ohne Cloud. | Einsteiger | CPU reicht für kleine Modelle · GPU (NVIDIA/AMD/Vulkan) oder Apple Silicon deutlich schneller | AGPL-3.0 |
| [Nod](de/nod-n8n.md) | KI-Agent mit eigenem Computer: Er erledigt Aufgaben auf echten Websites für dich und fragt vorher nach. | Etwas Erfahrung | Normaler PC reicht mit Cloud-Modell · lokaler Agent: ca. 2 GB Download, Virtualisierung (KVM/WSL 2) · lokales LLM braucht starke GPU | Apache-2.0 |
| [llama.cpp](de/llama-cpp.md) | Der Motor hinter Ollama und LM Studio – direkt nutzbar, mit eingebauter Chat-Oberfläche im Browser. | Etwas Erfahrung | CPU reicht für kleine Modelle · GPU oder Apple Silicon mit viel Speicher für große | MIT |
| [Llama App (Hugging Face)](de/llama-app.md) | Die offizielle Desktop-App zu llama.cpp: Modell aussuchen, mit einem Klick laden und lokal chatten. | Einsteiger | CPU reicht für kleine Modelle · ab 16 GB RAM oder GPU deutlich angenehmer | MIT (llama.cpp und Llama Windows) |
| [Orkas](de/orkas.md) | Desktop-App mit einem ganzen KI-Team: Ein Chef-Agent verteilt Aufgaben an 16 Spezial-Agenten | Etwas Erfahrung | CPU reicht (Cloud-Modell oder externes lokales Modell) · für lokale Modelle je nach Größe 16 GB RAM oder eine GPU | MIT |
| [LLM Hub](de/llm-hub.md) | Eine App für lokalen KI-Chat, Bilder, Video und Musik – auf Handy und PC, komplett offline | Einsteiger | Aktuelles Smartphone oder PC mit 16 GB RAM · Mac nur mit Apple Silicon und macOS 26 | PolyForm Noncommercial 1.0.0 (Quellcode offen, privat kostenlos, kommerziell nur mit Erlaubnis) |
| [Locally Uncensored](de/locally-uncensored.md) | Ein Desktop-Programm für alles: Chat, Bilder, Videos und Coding-Agent mit lokaler KI, ohne Terminal | Einsteiger | Chat: CPU mit 8 GB RAM reicht für 3B-Modelle · Bilder/Video ab 6–8 GB VRAM · Mac nur Apple Silicon (Beta) | AGPL-3.0 |
| [Project Maya](de/project-maya.md) | Lässt riesige offene Sprachmodelle wie GLM-5.3-Flash auf einer einzelnen Gaming-Grafikkarte laufen – mit Chat im Browser. | Fortgeschritten | NVIDIA ab RTX 20 (oder einige AMD-Karten mit ROCm 7) · mind. 32 GB RAM, besser 88 GB+ RAM und VRAM zusammen · schnelle NVMe-SSD mit 75–470 GB frei | MIT (Modelle mit eigenen Lizenzen) |
| [Odysseus](de/odysseus.md) | Selbst gehosteter KI-Arbeitsplatz mit Chat, Agenten, Recherche, Dokumenten, E-Mail und Notizen. | Etwas Erfahrung | CPU reicht für kleine Modelle · GPU (NVIDIA/AMD) deutlich schneller | AGPL-3.0-or-later |
| [Atomic Chat](de/atomic-chat.md) | Desktop-App für lokale Sprachmodelle mit eingebauter Modellsuche, Bild- und Audio-Studio und Agenten-Start per Klick | Einsteiger | CPU reicht für kleine Modelle · 8 GB RAM für 3B, 16 GB für 7B, 32 GB für 13B · GPU (Vulkan/Metal) beschleunigt | Apache-2.0 |
| [LM Studio Bionic](de/lm-studio-bionic.md) | Ein KI-Agent als Desktop-App: Lokale Modelle bearbeiten deine Ordner, PDFs, Tabellen und Präsentationen | Einsteiger | Läuft auf dem eigenen Rechner · ab 16 GB RAM oder GPU mit 8 GB VRAM für brauchbare Modelle, mehr Speicher = größere Modelle | Proprietär, für lokale Modelle kostenlos (Cloud-Modelle optional und kostenpflichtig) |
| [InferSSD / WiCi Infer](de/inferssd.md) | Lädt die Experten riesiger MoE-Modelle von der SSD und lässt so 800B-Modelle auf normalen PCs laufen. | Etwas Erfahrung | Kleine Modelle ab ca. 8 GB RAM · Große MoE-Modelle brauchen eine schnelle NVMe-SSD mit 250–500 GB freiem Platz und eine GPU mit 16 GB+ VRAM oder einen Mac mit viel Unified Memory | Apache-2.0 |
| [Linger](de/linger.md) | Persönlicher KI-Agent mit Gedächtnis, der lokal läuft und große Modelle auf normaler Hardware nutzt. | Etwas Erfahrung | Mac mit Apple Silicon ab 16 GB · Windows/Linux x64, NVIDIA ab 8 GB VRAM + 32 GB RAM empfohlen | Linger Open Source License (Apache 2.0 mit Zusatzbedingungen) |
| [LocalAI](de/localai.md) | Dein eigener KI-Server für Chat, Bilder, Sprache und Video – läuft komplett auf deinem Rechner, auch ohne GPU. | Etwas Erfahrung | CPU reicht · GPU (NVIDIA, AMD, Vulkan) macht es deutlich schneller | MIT |
| [AnythingLLM Desktop](de/anythingllm.md) | Desktop-App zum Chatten mit deinen eigenen PDFs und Dokumenten – lokal, privat und ohne Einrichtungsaufwand. | Einsteiger | CPU reicht für kleine Modelle · ab 16 GB RAM oder GPU bzw. Apple Silicon deutlich schneller | MIT |
| [DeepTutor](de/deeptutor.md) | Persönlicher KI-Nachhilfelehrer: erklärt Stoff, macht Quizze und lernt mit deinen eigenen Unterlagen. | Etwas Erfahrung | CPU reicht für die App · für lokale Modelle GPU ab 8 GB VRAM oder Apple Silicon empfohlen | Apache-2.0 |
| [LLM Wiki](de/llm-wiki.md) | Desktop-App, die aus deinen PDFs, Office-Dateien und Notizen selbstständig ein verlinktes KI-Wiki baut | Einsteiger | CPU reicht für die App · für lokale Modelle über Ollama ab 8 GB RAM, GPU beschleunigt · macOS nur Apple Silicon | GPL-3.0 |
| [OpenWork](de/openwork.md) | Desktop-App, in der KI-Agenten mit deinen lokalen Dateien arbeiten – freie Alternative zu Claude Cowork. | Einsteiger | CPU reicht mit Cloud-Modell (eigener API-Schlüssel) · lokal über Ollama: ab 16 GB RAM oder GPU ab 8 GB VRAM empfehlenswert | MIT (außer Team-Modul ee/, das nur als Quelltext einsehbar ist) |
| [Strata](de/strata.md) | Lokale KI-Engine mit Desktop-App: Lässt auch sehr große Sprachmodelle auf deinem Gaming-PC oder Mac laufen. | Etwas Erfahrung | NVIDIA-RTX-, unterstützte AMD-Radeon- oder Intel-Arc-GPU (Arc nur unter Linux) bzw. Apple-Silicon-Mac ab macOS 15 · wie viel VRAM und RAM du brauchst, hängt vom Modell ab · SSD empfohlen | MIT |
| [oMLX](de/omlx.md) | Lokaler KI-Server für Apple-Silicon-Macs mit Menüleisten-App, eingebautem Chat und Modell-Download | Einsteiger | Nur Mac mit Apple Silicon (M1–M5) und macOS 15 Sequoia oder neuer · 16 GB RAM oder mehr empfohlen | Apache-2.0 |
| [Magnitude](de/magnitude.md) | Lokale KI-App, die große Sprachmodelle auf GPU, Arbeitsspeicher und SSD verteilt – auch ohne Profi-Hardware | Einsteiger | CPU reicht · Apple Silicon, NVIDIA, AMD oder Intel GPU deutlich schneller · schnelle NVMe-SSD hilft bei großen Modellen | Apache-2.0 |
| [Hermes Agent](de/hermes-agent.md) | Persönlicher KI-Agent von Nous Research, der sich an dich erinnert und aus erledigten Aufgaben dazulernt. | Etwas Erfahrung | CPU reicht für den Agenten · für lokale Modelle mit Ollama GPU ab 8–12 GB VRAM oder Mac mit 16 GB+ empfohlen | MIT |
| [llmfit](de/llmfit.md) | Zeigt dir, welche Sprachmodelle auf deinem Rechner wirklich flüssig laufen – bevor du sie herunterlädst. | Einsteiger | CPU reicht · erkennt NVIDIA-, AMD- und Intel-GPUs sowie Apple Silicon | MIT |

## Coding

KI-Assistenten, die mit dir programmieren – im Terminal oder im Editor.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Aider](de/aider.md) | KI-Programmierpartner im Terminal, der direkt in deinem Projekt Code schreibt. | Etwas Erfahrung | qwen3-coder:30b braucht ca. 20 GB (V)RAM · kleiner: qwen2.5-coder:7b | Apache-2.0 |
| [OpenCode](de/opencode.md) | Der beliebteste offene Coding-Agent: plant, schreibt und testet Code direkt in deinem Projekt. | Etwas Erfahrung | qwen3-coder:30b braucht ca. 20 GB (V)RAM · Cloud-Modelle gehen auf jedem Rechner | MIT |
| [Continue](de/continue.md) | KI-Autovervollständigung und Chat direkt in VS Code – mit lokalen Modellen. | Einsteiger | Autovervollständigung: qwen2.5-coder:1.5b läuft fast überall | Apache-2.0 |
| [T3 Code](de/t3-code.md) | Eine Oberfläche für deine Coding-Agenten: Claude Code, Codex, OpenCode und Co. in einem Fenster steuern. | Etwas Erfahrung | CPU reicht · die Rechenarbeit übernimmt der angebundene Agent | MIT |
| [Orca](de/orca-ide.md) | Desktop-App, die mehrere KI-Coding-Agenten parallel arbeiten lässt – jeder in seinem eigenen Arbeitsbereich. | Etwas Erfahrung | CPU reicht (die Rechenarbeit machen die Agenten bzw. ihre Modelle) | MIT |
| [goose](de/goose.md) | Freier KI-Agent für Desktop und Terminal, der Code schreibt, ausführt und testet – auch mit lokalen Modellen. | Einsteiger | Mit Cloud-Anbieter reicht jeder PC · lokale Modelle: je nach Modellgröße viel RAM oder eine GPU | Apache-2.0 |

## Bilder erzeugen

Aus Text werden Bilder: von schnellen Skizzen bis zu fotorealistischen Szenen.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [ComfyUI](de/comfyui.md) | Das Profi-Werkzeug für Bild- und Video-KI – mit fertigen Vorlagen. | Etwas Erfahrung | NVIDIA-GPU ab 8 GB empfohlen, Apple Silicon geht auch | GPL-3.0 |
| [SDXL Turbo](de/sdxl-turbo.md) | Bilder aus Text in unter einer Sekunde – perfekt zum Reinschnuppern in Colab. | Einsteiger | ab 8 GB VRAM, Colab T4 reicht | Stability AI Non-Commercial |
| [Easy Diffusion](de/easy-diffusion.md) | Bilder aus Text per Ein-Klick-Installer erzeugen – im Browser bedienbar, komplett offline auf deinem Rechner. | Einsteiger | CPU reicht (langsam) · NVIDIA/AMD-GPU ab 2 GB VRAM oder Apple M1–M4 · mind. 8 GB RAM, 25 GB frei | MIT-ähnlich mit Nutzungsbeschränkungen (CreativeML Open RAIL-M) |
| [Stability Matrix](de/stability-matrix.md) | Ein Programm installiert und verwaltet ComfyUI, Forge, Fooocus & Co. – samt gemeinsamer Modell-Bibliothek. | Einsteiger | Nvidia-GPU ab 6–8 GB VRAM empfohlen · Mac nur mit Apple Silicon · viel Speicherplatz für Modelle | AGPL-3.0 (Quellcode); fertige Programmdateien unter eigener EULA |
| [Invoke (InvokeAI)](de/invoke.md) | Kreativstudio für KI-Bilder mit Leinwand, Ebenen und Galerie – komplett auf deinem Rechner. | Einsteiger | GPU ab 4 GB VRAM (SD 1.5), 8 GB für SDXL/Z-Image · Nvidia ab GTX 16xx, AMD, Intel Arc · Mac ab M1, 16 GB RAM empfohlen | Apache 2.0 (Modelle haben eigene Lizenzen) |

## Bilder bearbeiten

Fotos hochskalieren, schärfen und freistellen – mit einem Klick.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Upscayl](de/upscayl.md) | Fotos per KI hochskalieren und schärfen – als normale App. | Einsteiger | GPU mit Vulkan-Unterstützung (fast jede Grafikkarte) | AGPL-3.0 |
| [rembg](de/rembg.md) | Hintergrund von Fotos automatisch entfernen. | Einsteiger | CPU reicht | MIT |
| [Krita AI Diffusion](de/krita-ai-diffusion.md) | KI-Plugin für das Malprogramm Krita: Objekte entfernen, Bilder erweitern und hochskalieren. | Etwas Erfahrung | GPU ab 6 GB VRAM empfohlen (Nvidia ab RTX 2060, AMD, Intel Arc ab 8 GB) · Mac ab M1 · CPU geht, ist aber sehr langsam | GPL-3.0 |
| [Koharu](de/koharu.md) | Manga-Übersetzer für den Desktop: erkennt Text, entfernt ihn aus dem Bild und setzt die Übersetzung ein. | Etwas Erfahrung | GPU nötig: NVIDIA ab Turing (Treiber R580+), AMD per ROCm oder Apple Silicon · Vulkan geht auch, aber langsamer | MIT oder Apache-2.0 (wahlweise) |

## Video

Kurze Videoclips aus Text oder einem Standbild erzeugen.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Wan 2.2](de/wan.md) | Videos aus Text oder einem Bild erzeugen – eines der besten offenen Videomodelle. | Fortgeschritten | NVIDIA-GPU ab 8 GB VRAM, ideal 24 GB (z. B. RTX 3090/4090), 32 GB RAM, ca. 17 GB Speicherplatz | Apache-2.0 |
| [LTX Desktop](de/ltx-desktop.md) | Open-Source-App von Lightricks: Videos mit Ton per LTX-2.5 lokal erzeugen und gleich im Editor schneiden. | Etwas Erfahrung | NVIDIA-GPU mit CUDA ab 24 GB VRAM (32 GB empfohlen), 32 GB RAM, 100 GB+ freier Speicher · Mac: Apple Silicon ab macOS 26, für volle lokale Erzeugung 48 GB+ RAM | Apache-2.0 (App); Modellgewichte unter eigener LTX-Community-Lizenz |
| [Phosphene](de/phosphene.md) | Mac-App für KI-Videos mit Ton, Bilder, Stimmen und Songs – läuft nach dem Modell-Download komplett offline. | Einsteiger | Nur Mac mit Apple-Chip (M1 oder neuer) · ab 16 GB RAM, für alles 32 GB+ · ca. 40 GB freier Speicher | MIT (App); Modelle mit eigenen Lizenzen |
| [MoneyPrinterTurbo](de/moneyprinterturbo.md) | Gib ein Thema ein und bekomme ein fertiges Kurzvideo mit Skript, Stimme, Untertiteln und Musik. | Etwas Erfahrung | CPU reicht (mind. 4 Kerne, 4 GB RAM) · GPU nicht nötig | MIT |
| [AutoClip](de/autoclip.md) | Macht aus langen Podcasts, Interviews und Vorträgen per Link fertige Kurzclips mit Untertiteln. | Einsteiger | CPU reicht · GPU beschleunigt Transkription und lokale Modelle | MIT |
| [FreeVideo](de/freevideo.md) | Erzeugt mit MiniMax H3 KI-Videoclips auf deinem eigenen Rechner, schon ab 8 GB Grafikspeicher. | Einsteiger | NVIDIA-GPU ab 8 GB VRAM + 16 GB RAM · Mac mit Apple Silicon (Vorabversion, getestet mit 24 GB) | Apache 2.0 (Code) · MiniMax H3 Community License (Modell, mit Nutzungsbeschränkungen) |
| [HyperFrames](de/hyperframes.md) | HeyGens Open-Source-Videobaukasten: Dein KI-Agent baut Clips aus HTML, du renderst lokal als MP4. | Fortgeschritten | CPU reicht · Node.js 22.19+ und FFmpeg nötig | Apache-2.0 |

## Text zu Sprache

Natürliche Stimmen zum Vorlesen, auch auf Deutsch.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Piper](de/piper.md) | Schnelle, natürliche Vorlesestimmen – auch auf Deutsch, ohne Grafikkarte. | Einsteiger | CPU reicht | GPL-3.0 |
| [Chatterbox](de/chatterbox.md) | Ausdrucksstarke Stimmen in 23 Sprachen – und Stimmen klonen aus wenigen Sekunden Audio. | Etwas Erfahrung | NVIDIA-GPU empfohlen, Colab T4 reicht | MIT |
| [Voicebox](de/voicebox.md) | Lokales KI-Sprachstudio: Stimmen klonen, Texte vorlesen lassen und diktieren, ohne Cloud | Etwas Erfahrung | CPU reicht (z. B. mit Kokoro) · GPU oder Apple Silicon deutlich schneller | MIT |
| [VoiceStudio](de/voicestudio.md) | Lokale ElevenLabs-Alternative: Stimmen klonen, Hörbücher erstellen und Videos vertonen, alles auf deinem Rechner | Einsteiger | CPU reicht (langsamer) · NVIDIA-GPU oder Apple Silicon (M-Chip) deutlich schneller | AGPL-3.0 (App), Modelle mit eigenen Lizenzen |
| [Yovoice](de/yovoice.md) | Offline-Sprachstudio: Text vorlesen, Stimmen klonen und sogar Songs erzeugen – ohne Cloud und Zeichengebühren | Einsteiger | CPU reicht (Linux standardmäßig CPU, Vulkan-GPU optional) · Mac mit Apple Silicon via Metal · NVIDIA-GPU unter Windows deutlich schneller · Song-Modell ca. 10 GB | Apache-2.0 (Modelle teils mit eigener Lizenz) |
| [VoxCPM2](de/voxcpm.md) | Stimmen klonen oder per Beschreibung erfinden – in 30 Sprachen, auch Deutsch, mit Oberfläche im Browser. | Etwas Erfahrung | NVIDIA-GPU mit ca. 8 GB VRAM empfohlen · Apple Silicon möglich · CPU geht, ist aber langsam | Apache-2.0 |

## Sprache zu Text

Sprachaufnahmen, Interviews und Videos automatisch abtippen.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Buzz](de/buzz.md) | Audio und Videos per Klick abtippen lassen – als normale App. | Einsteiger | CPU reicht, GPU ist schneller | MIT |
| [Handy](de/handy.md) | Diktieren statt tippen – Taste drücken, sprechen, der Text landet in jedem Programm. | Einsteiger | CPU reicht (Parakeet V3), mit Grafikkarte schneller · Modelle 0,5–1,6 GB | MIT |
| [faster-whisper](de/faster-whisper.md) | Spracherkennung mit Whisper – bis zu viermal schneller, für eigene Skripte. | Etwas Erfahrung | CPU geht (int8), NVIDIA-GPU deutlich schneller | MIT |
| [OpenWhispr](de/openwhispr.md) | Diktier-App für alle Systeme: Tastenkürzel drücken, sprechen – der Text landet direkt im aktiven Programm. | Einsteiger | CPU reicht · GPU oder Apple Silicon macht die lokale Erkennung schneller | MIT |
| [Hex](de/hex-diktat.md) | Lokales Diktieren: Taste gedrückt halten, sprechen, loslassen – der Text landet direkt in jeder App. | Einsteiger | CPU reicht · Mac nur mit Apple Silicon | MIT |
| [Yogurt](de/yogurt.md) | Desktop-App, die Videocalls lokal aufnimmt, abtippt und zusammenfasst, ohne Cloud und ohne Abo. | Einsteiger | mind. 8 GB RAM · Mac nur mit Apple Silicon (macOS 14.4+) · ca. 20 GB freier Speicher für die Modelle | MIT |
| [Meetily](de/meetily.md) | Meeting-Assistent, der Besprechungen aufnimmt, lokal abtippt und dir eine Zusammenfassung schreibt | Einsteiger | CPU reicht (Windows: x64 mit AVX2) · Apple Silicon oder GPU macht es schneller | MIT |
| [noScribe](de/noscribe.md) | Tippt Interviews und Gespräche offline ab, erkennt Sprecher und bringt einen eigenen Korrektur-Editor mit. | Einsteiger | CPU reicht · NVIDIA-GPU (RTX 20xx+, ab 6 GB VRAM) deutlich schneller · Mac: Apple Silicon, ab macOS 14 | GPL-3.0 |
| [Vibe](de/vibe-transcribe.md) | Desktop-App, die Audio und Video offline abtippt – mit Untertiteln, Sprechererkennung und Übersetzung. | Einsteiger | CPU reicht · GPU (NVIDIA/AMD/Intel) oder Apple Silicon deutlich schneller | MIT |
| [OpenLess](de/openless.md) | Taste halten, sprechen, loslassen: Deine Worte landen als sauberer Text direkt am Cursor in jeder App. | Einsteiger | CPU reicht · macOS ab 14, Windows 10/11 (64 Bit), Linux x86_64 | AGPL-3.0 (ab 2.0; 1.x unter MIT) |
| [Anarlog](de/anarlog.md) | KI-Notizblock für Besprechungen: nimmt auf, tippt ab und fasst zusammen – ohne Bot im Meeting. | Einsteiger | Mac ab macOS 15 (live nur mit Apple Silicon) · Windows/Linux: x64-CPU mit AVX2 | MIT (Enterprise-Teile kommerziell) |

## Musik

Komplette Songs mit Gesang aus einer kurzen Beschreibung.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [ACE-Step 1.5](de/ace-step.md) | Komplette Songs mit Gesang aus einem Text-Prompt erzeugen. | Etwas Erfahrung | NVIDIA-GPU empfohlen, XL-Modelle ab 12 GB VRAM | MIT |
| [ACE Music V1 Flash](de/ace-music-v1-flash.md) | Ganze Songs mit Gesang aus einer kurzen Beschreibung – lokal, schneller generiert als abgespielt. | Etwas Erfahrung | GPU ab 8 GB VRAM oder Apple Silicon · CPU möglich, aber langsam · ca. 13 GB Speicherplatz | Apache-2.0 (Code) · Modellgewichte: ACE Music v1 Flash Community License |
| [Ultimate Music Studio (YuE2 Studio)](de/yue2-studio.md) | Musikstudio für den eigenen PC: ganze Songs mit Gesang aus Stil und Liedtext, samt editierbarer Partitur. | Einsteiger | GPU ab 6 GB VRAM empfohlen (NVIDIA am schnellsten, AMD/Intel experimentell) · CPU sehr langsam · 4–10 GB Speicherplatz pro Modellsatz | App: MIT · YuE2-Modelle: CC BY-NC 4.0 mit Zusatzerlaubnis für einzelne Kreative |

## Dokumente

PDFs und Office-Dateien in sauberen Text für KI verwandeln.

| Tool | Was es macht | Niveau | Hardware | Lizenz |
|---|---|---|---|---|
| [Docling](de/docling.md) | PDFs, Word und PowerPoint in sauberes Markdown umwandeln – inklusive Tabellen. | Einsteiger | CPU reicht | MIT |
| [LiteParse](de/liteparse.md) | Wandelt PDFs, Scans und Office-Dateien schnell und lokal in sauberen Text oder Markdown für KI um | Etwas Erfahrung | CPU reicht, keine Grafikkarte nötig · OCRia-nano-Modelle etwa 60–75 MB | Apache 2.0 (Programm) · OCRia-nano-Modelle: modifizierte Open RAIL-M (privat und für kleine Firmen frei) |
| [MinerU](de/mineru.md) | Wandelt komplizierte PDFs mit Tabellen, Formeln und Spalten in sauberes Markdown um, lokal und mit Weboberfläche. | Etwas Erfahrung | CPU reicht (ab 2 GB RAM, Stufe basic) · für Stufe standard 8 GB RAM, GPU/Apple Silicon schneller | MinerU Open Source License (Apache 2.0 mit Zusatzbedingungen) |
| [GenOffice](de/genoffice.md) | Freie Office-Suite mit eingebautem KI-Assistenten – Word, Excel, PowerPoint und PDF, auch mit lokalen Modellen. | Einsteiger | CPU reicht · für lokale KI zusätzlich ein Modellserver wie Ollama | Apache-2.0 (Ordner ee/ unter Enterprise-Lizenz) |

## Ohne Installation ausprobieren

Diese Notebooks laufen in Google Colab auf einer kostenlosen T4-GPU. *Laufzeit → Laufzeittyp ändern → T4 GPU* wählen, dann *Laufzeit → Alle ausführen*. Die Notebooks selbst sind auf Englisch.

- [Ollama](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/ollama.ipynb): Der einfachste Weg, KI-Modelle wie Gemma, Qwen oder Llama lokal zu nutzen.
- [SDXL Turbo](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/sdxl-turbo.ipynb): Bilder aus Text in unter einer Sekunde – perfekt zum Reinschnuppern in Colab.
- [rembg](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/rembg.ipynb): Hintergrund von Fotos automatisch entfernen.
- [Piper](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/piper.ipynb): Schnelle, natürliche Vorlesestimmen – auch auf Deutsch, ohne Grafikkarte.
- [Chatterbox](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/chatterbox.ipynb): Ausdrucksstarke Stimmen in 23 Sprachen – und Stimmen klonen aus wenigen Sekunden Audio.
- [faster-whisper](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/faster-whisper.ipynb): Spracherkennung mit Whisper – bis zu viermal schneller, für eigene Skripte.
- [Docling](https://colab.research.google.com/github/tokenstrom/awesome-local-ai/blob/main/colab/docling.ipynb): PDFs, Word und PowerPoint in sauberes Markdown umwandeln – inklusive Tabellen.

## Mitmachen

Du kennst ein Tool, das hier fehlt, oder ein Befehl funktioniert nicht mehr? Siehe [CONTRIBUTING.md](CONTRIBUTING.md) oder eröffne ein Issue.

## Lizenz

Die Liste steht unter [CC BY 4.0](LICENSE): frei nutzbar mit Link auf dieses Repository oder auf tokenstrom.de. Die Befehle kommen ohne Gewähr. Lies sie, bevor du sie ausführst.

---

*Diese Datei wird aus `tools.json` erzeugt. Änderungswünsche bitte als Issue.*
