<p align="right"><a href="README.md">한국어</a> · <b>English</b></p>

<p align="center"><img src="bada-banner.jpg" width="560" alt="BADA"></p>

<h1 align="center">BADA (바다) <sup>beta</sup></h1>

<p align="center"><b>AI that runs on your own computer.</b><br>
Install once, download an AI model, chat with it, and hand it work such as summarizing documents or researching the web.<br>
The model runs on this PC, with no fees.</p>

<p align="center">
<a href="https://github.com/BlueskyISK/BADA-releases/releases/latest"><b>Download the latest version</b></a> ·
<a href="#why-try-bada">Why BADA</a> ·
<a href="#install">Install</a> ·
<a href="#what-it-does">What it does</a> ·
<a href="#speed">Speed</a> ·
<a href="https://github.com/BlueskyISK/BADA-releases/issues">Report a problem</a>
</p>

> The BADA interface is in **Korean** for now. Commands, the API and this page are also available in English.

---

## What is BADA

BADA runs AI models **directly on your PC**. On first start it measures this PC's GPU, memory and disk, tells you which model sizes will run and how fast, and gets the model you pick ready to chat.

- **Models run on your PC**: no cloud AI service and no fees. Features that use the internet, such as web search, weather and Gmail, connect only when you use them ([Privacy](#privacy)).
- **Fast on ordinary laptops**: BADA's engine measures each PC and decides how to spread the model and the conversation memory across GPU memory, RAM and SSD. 30B-class models run even on a laptop with a 6 GB GPU.
- **Remembers long conversations and documents**: documents it has read and conversations are saved on the SSD, so after a restart a long-document conversation picks up in seconds instead of re-reading the document.
- **Work, not just chat**: it can summarize a folder of documents into a file, or research the web and produce a Word report and an Excel table with sources.

## Why try BADA

ollama is the most widely used program for running AI on your own PC. BADA was built **by running the same model files side by side with ollama on the same PCs**. Every number below comes from those measurements (conditions under [Speed](#speed)).

**1. Fast even with models bigger than your GPU.**
The more a model overflows GPU memory, the faster BADA is in comparison. On a laptop with a 6 GB GPU, chat generation was **4.1×** faster for Llama 3.1 8B (38.7 vs 9.5 tok/s), 3.0× for Mi:dm 2.0 Base 11.5B (12.2 vs 4.0), 2.1× for Gemma 4 12B (9.0 vs 4.2) and 2.1× for Qwen4 35B-A3B (24.0 vs 11.6). Across 22 models × 8 scenarios on this laptop: **BADA faster 120, about the same 54, slower 2**. On an RTX 4090 with VRAM limited to 8-16 GB, Qwen3 30B-A3B chat was also 2.1 to 3.0× faster (see [Speed](#speed); nearly the v0.4.4 engine).

**2. Pick up long-document conversations right away.**
BADA saves documents it has read and conversations on the SSD. Continuing a conversation about a ~27K-token document after restarting took ollama **1 to 29 minutes** depending on the model (4 minutes or more for 19 of 22), because it reads the document again from the start; BADA took **0.4 to 6.7 seconds**. Opening a new chat on a document already read was also faster with BADA for 18 of 22 models (3 about the same, 1 slower; e.g. Gemma 4 12B 1.5 s vs 10.5 s).

**3. Korean office work, inside your PC.**
The ollama app accepts dragged text and PDF files ([ollama app announcement](https://ollama.com/blog/new-app)). BADA also reads **Hangul (.hwp, .hwpx)**, Word, Excel and PowerPoint files, pictures and scanned PDFs, and when you hand it a job it delivers **a Word report and an Excel table**. Web findings come with sources, and overwriting, deleting or sending always asks first. Where the ollama app connects to and launches outside coding tools such as Claude Code and Codex, BADA has this work agent built in. The interface is Korean, and Korean models such as Kakao Kanana-2 and KT Mi:dm 2.0 are in the list.

**4. It picks models that fit your PC.**
After install BADA measures GPU, RAM and disk speed, shows the expected speed of each model on this PC, and lists the fastest first. Every model in the list was compared with ollama as above.

**5. Less waiting when several jobs run at once.**
With 8 conversations sent at the same time (3 models), total throughput was 1.2 to 2.5× higher, all requests finished 1.3 to 1.9× sooner, and the slowest 5% got their first word 3 to 5× sooner. However, the median time to first word was shorter with ollama for 2 of the 3 models.

**6. Choose your web search services, with automatic fallback.**
ollama's web search goes through ollama.com servers and needs an API key from an ollama account ([official docs](https://docs.ollama.com/capabilities/web-search)). BADA connects from this PC directly to the search services. Wikipedia (Korean Wikipedia for Korean questions) and the local index on this PC need no account; general web search uses your own Tavily or Firecrawl key. With both keys, when one runs out of free quota or is blocked, BADA passes the search to the other. Korean questions look for Korean pages first.

**7. Your ollama tools keep working.**
BADA serves an ollama-style API. Programs made for ollama, such as Open WebUI or editor extensions, work by changing the address to `http://127.0.0.1:11500`.

### Where ollama is better or about the same

- **When the model fits in GPU memory**: with small models (1-4B) that fit in GPU memory, chat speed and document reading are about the same as ollama. BADA's advantage is largest for models bigger than GPU memory and for long documents. On an RTX 4090, when the model fit in VRAM, chat was about the same as ollama or up to 5% slower, and a first document read was up to 22% slower in one case (see [Speed](#speed)).
- **CPU only, no GPU**: reading a long document for the first time can still be 4-11% slower than ollama (being fixed). The CPU-only comparison was faster 28, about the same 4, slower 21.
- **Mac**: on a MacBook Air M2 8 GB, faster 37, about the same 20, slower 2, so many results are close.
- **Picture input**: ollama can send pictures straight to vision chat models. From 0.4.9 BADA reads pictures and scanned PDFs too, but it needs a separate picture-reading model (about 4.5 GB) on first use, and formats like webp and heic are not read yet.
- **Number of models and cloud models**: ollama offers far more models and cloud models. BADA lists only models it has measured (other GGUF files can be added with `bada add`) and has no cloud models.
- **Embeddings, ollama-style tool calls**: not yet in BADA's ollama-compatible API.

## Install

> **BADA is a free beta.** Things may still need fixing, so please report problems and ideas in [Issues](https://github.com/BlueskyISK/BADA-releases/issues). The Windows version has been checked on real PCs; the Mac and Linux versions were checked (install, chat, update, uninstall) on GitHub's virtual machines.

### Windows 10/11 (64-bit)

**Installer**: download `BadaSetup-<version>.exe` from the [latest release](https://github.com/BlueskyISK/BADA-releases/releases/latest) and run it. No administrator rights needed.

> The installer is not code-signed yet, so Windows may show a "Windows protected your PC" screen. Click **More info → Run anyway**. Updates installed by BADA do not show this screen.

**One line in a terminal (cmd)**:

```bat
curl -fsSL -o "%TEMP%\bada-install.ps1" https://github.com/BlueskyISK/BADA-releases/releases/latest/download/install.ps1 && powershell -NoProfile -ExecutionPolicy Bypass -File "%TEMP%\bada-install.ps1"
```

When it finishes, open BADA from the Start menu or the BADA icon in the taskbar tray.

### Mac (Apple Silicon, M1 or later) · Linux (x86-64)

```sh
curl -fsSL https://github.com/BlueskyISK/BADA-releases/releases/latest/download/install.sh | sh
```

In a new terminal window, `bada open` opens BADA in your browser. No administrator rights needed; running the same command again updates, and adding `-s -- --uninstall` (`... | sh -s -- --uninstall`) removes it.

- Mac: macOS 13.3 or later, Apple Silicon only (no Intel Macs yet). Uses the GPU through Metal.
- Linux: glibc 2.35 (Ubuntu 22.04) or later. Uses the GPU (NVIDIA, AMD, Intel) when a Vulkan driver is present, otherwise the CPU.
- Mac and Linux have no app window or tray icon yet, and speech and picture/video generation are Windows only.

### Which PCs can run it

| | Minimum | Recommended |
|---|---|---|
| Memory (RAM) | 8 GB (small 1-4B models) | 16 GB or more (24 GB for 30B-class MoE models) |
| GPU | Not required (runs on the CPU) | NVIDIA GeForce GTX 16 / RTX series, 6 GB or more |
| Disk | 1-20 GB per model | NVMe SSD |

On Windows BADA picks the CUDA engine for NVIDIA GPUs, Vulkan for other GPUs (AMD, Intel), and the CPU engine when there is no GPU. The **내 PC 성능** (My PC) screen tells you which models will run comfortably.

## What it does

### Chat
- Pick a model and chat. For thinking models the thinking is shown folded, apart from the answer.
- Drop a file into the chat and BADA reads it: text, Word (.docx), Excel (.xlsx), PowerPoint (.pptx), PDF, Hangul (.hwp, .hwpx).
- Pictures (png, jpg, gif, bmp) and scanned PDFs (up to 20 pages) are read by a picture-reading model on your PC; pictures never leave the PC. The model (about 4.5 GB) is downloaded on first use.
- Turn on **web search** and BADA searches and reads pages when needed, answering with sources. Wikipedia and a local index of sites and RSS feeds you choose (stored on this PC) need no key; general web search uses your own Tavily or Firecrawl key (entered on the agent settings page). With both, a blocked one hands over to the other.

### Hand it work (작업 → 업무)
- Give it a job like "summarize the 5 documents in this folder into one file" or "the state of EV chargers in Korea as a Word report and an Excel table". BADA makes a plan, reads files and searches the web step by step, and creates the result files.
- Under each report BADA adds a record written by the program itself (files read, files made, numbers not found in what was read), so you can check what the AI actually did.
- Reading is automatic, but **overwriting, deleting and sending always ask first.** Text read from web pages and documents is treated as data, never as instructions.
- If a job stops or BADA restarts, it continues from the last saved step. Jobs can also run every day at a set time.
- It can pull to-do lists out of chats exported from the KakaoTalk PC app and from Gmail (experimental, read-only, needs your own Google client).

### Speech and pictures (Windows)
- Transcription: audio files or recordings to text (Whisper).
- Read aloud: text to speech (Supertonic 3, Qwen3-TTS).
- Pictures and short videos (FLUX.2 klein, Z-Image-Turbo, Wan 2.2).

### Coding
- Chat with coding models (Qwen3-Coder, Qwen2.5-Coder, DeepSeek-Coder-V2-Lite).

### With other programs
- BADA serves an ollama-style API at `http://127.0.0.1:11500`. Programs that use ollama, such as Open WebUI or editor extensions, use BADA's models once you change the address.
- In a terminal, `bada run <model>` starts a chat, `bada check` measures the PC, and `bada list` shows downloaded models.

## Models

BADA lists models **fastest on this PC first**, and can also sort by parameter count or specialty (coding, Korean). Every model in the list has been measured.

| Kind | Models |
|---|---|
| Korean | Kanana-2 3B · 30B-A3B (Kakao), Mi:dm 2.0 Mini · Base (KT) |
| General | Qwen4 35B-A3B, Qwen3 30B-A3B, Gemma 4 (E4B · 12B · 26B-A4B), gpt-oss-20b, Llama 3.1 8B · 3.2 3B, Phi-4-mini, LFM3 1.7B, MiMo-V2.6 9B, GLM-4.7-Flash, Muse Glimmer 1.5 30B |
| Thinking | DeepSeek-R1-0528 8B, DeepSeek-R1-Distill 14B |
| Coding | Qwen3-Coder 30B-A3B, Qwen2.5-Coder 7B, DeepSeek-Coder-V2-Lite 16B |

Model files are not bundled; only the models you pick are downloaded from Hugging Face (a few from the ollama model registry). Each model has its own license, shown in full on its model card. GGUF files not in the list can be used with `bada add` (marked as not measured).

## Speed

The same model files were loaded into BADA and ollama 0.40.21 and measured with the same scenarios. The PC is an **ordinary laptop**: Intel i7-9750H, 24 GB RAM, **GeForce GTX 1660 Ti Max-Q 6 GB**, NVMe SSD, Windows, 32K context, 2026-12-08 to 12-21.

| Model (laptop, 6 GB GPU) | Chat generation, BADA / ollama | Continue a 27K-document chat after restart, BADA / ollama |
|---|---|---|
| Llama 3.1 8B | **38.7** / 9.5 tok/s | **1.1 s** / 393 s |
| Qwen3 30B-A3B | **28.5** / 14.4 tok/s | **2.0 s** / 460 s |
| gpt-oss-20b | **20.6** / 14.2 tok/s | **1.5 s** / 224 s |
| Qwen4 35B-A3B | **24.0** / 11.6 tok/s | **1.8 s** / 324 s |

- 22 models × 8 scenarios (chat generation, reading 8K/16K/27K-token documents, answering about a document, switching between document chats, new chat on a read document, continuing after restart): **BADA faster 120, about the same 54, slower 2** (faster/slower means a difference of more than 5%).
- Small models (1-4B) that fit in GPU memory chat at about the same speed as ollama; the gap is large for models bigger than GPU memory and for long documents.
- Reading a new document takes about the same time or a little less with BADA (e.g. gpt-oss-20b 8K tokens 42.9 s vs 50.8 s; Kanana-2 3B 43.9 s vs 43.9 s).
- Other PCs: MacBook Air M2 8 GB faster 37, about the same 20, slower 2. Same laptop on CPU only: faster 28, about the same 4, slower 21 (first read of long documents 4-11% slower, being fixed).
- On an RTX 4090 desktop (i9-14900K, 64 GB RAM, 2026-12-23) we also limited VRAM use to 8/12/16 GB to imitate smaller graphics cards (these are not results from real 8/12/16 GB cards). The measured engine contains v0.4.4's speed-related changes (MoE fully on the GPU when it fits, placement for the free VRAM, the sampler fix), but it is not exactly the v0.4.4 build: it also had a 'guess tokens at non-zero temperature' change that v0.4.4 leaves out (it made no difference in these runs), and it lacked some of v0.4.4's conversation-saving fixes. Chat speeds for models that fit were measured with the sampler fix in.
  - **When the model overflows the limit**: chat generation for Qwen3 30B-A3B was 2.2× at 8 GB (69.7 vs 31.3 tok/s), 3.0× at 12 GB (127.3 vs 43.1), 2.1× at 16 GB (158.1 vs 76.0), and gpt-oss-20b 1.5× at 8 GB (60.8 vs 41.5). First read of a 27K-token document was 1.1 to 2.3× faster, and continuing after restart took 0.6-0.8 s vs 8.6-29.2 s.
  - **When the model fits**: chat generation is about the same or up to 5% slower (temperature 0.8, top_p 0.9). At 24 GB: Qwen4 35B-A3B 130.7 vs 131.9 tok/s, Qwen3 30B-A3B 229.7 vs 237.9, Llama 3.1 8B 151.6 vs 159.1; within limits, gpt-oss-20b 234.1 vs 245.6 at 16 GB and 110.3 vs 100.2 at 12 GB (BADA 1.1×). First document reads ranged from 0.78 to 1.23×; gpt-oss-20b's 8K read at 12 GB was 22% slower with BADA (1.43 s vs 1.11 s). Continuing after restart took 0.2-0.6 s with BADA vs 2.5-4.3 s with ollama.
- Results vary with the PC and the model.

## Privacy

- Models run on this PC. Conversations, files and remembered facts are stored only on this PC (Windows: `%USERPROFILE%\.bada`, Mac/Linux: `~/.bada`).
- BADA connects only to the places below, and only when you use that feature.

| When | Where | What is sent |
|---|---|---|
| Downloading a model | Hugging Face, the ollama model registry for some models | The file address |
| Checking for updates | GitHub (this repository) | Nothing (reads a version file) |
| Web search | Wikipedia (Korean, English) | The search words |
| Web search (with your key) | Tavily, Firecrawl | The search words, your API key |
| Local index | Sites and RSS feeds you chose | Page requests |
| Reading pages, web research in jobs | Pages from search results, Naver and Daum search pages | Search words, page addresses |
| Weather | MET Norway, Wikidata | The place name, its location |
| Gmail (experimental, only when set up) | Google (sign-in, Gmail API) | Your account sign-in, mail read requests |

- Conversations are not sent to any outside AI service. With web search on, though, search words the AI writes from the conversation go to the search service.
- Passwords and API keys (web search keys included) are not written in settings files: they are kept in Windows Credential Manager (on Mac/Linux, a file only you can read). The AI model never sees the keys, and they are masked if they appear in results.

## Updates

BADA checks for new versions itself and shows them at the bottom left of the window and in the tray. **지금 업데이트** (Update now) installs the new version and keeps your models, conversations and settings. In a terminal: `bada update`.

## Reporting problems and feedback

Please open an [Issue](https://github.com/BlueskyISK/BADA-releases/issues). These help us fix things faster:

- BADA version (update screen or `bada version`) and OS
- GPU and RAM from `bada check`
- What you did and what happened, and if possible the log (`.bada\logs\serve.log`)

For questions or requests, email [insooge@gmail.com](mailto:insooge@gmail.com).

## License

From 0.4.9, BADA is under its own license (`LICENSE.txt` in the install folder). Individuals may use it free of charge, and you may sell what you make with BADA, such as text or images, or use it to earn revenue. Selling or renting BADA itself, running a paid service with BADA, or putting BADA into a product or service that is sold requires a separate agreement. Instead of re-uploading the installer elsewhere, please share the address of this page.

Your output is subject to the license of the model that made it. Output made with a model licensed for non-commercial use only may not be usable commercially, so check the license on the model card.

Versions up to 0.4.8 were distributed under the MIT license. Notices for the bundled open-source software are in `THIRD_PARTY_NOTICES.txt` in the install folder. This repository holds only installers and update information; the source code is not published.

---

한국어: [README.md](README.md)
