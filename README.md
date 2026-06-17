# ai-toolbox-underground

> 10 AI tools real builders run quietly.
> covers everything: image, video, music, voice, code, local.
> no midjourney, no chatgpt, no sora.

each entry has: what it does, why it's underground, what
it replaces, setup, honest pros/cons, and a link.

---

## the list

| # | tool | category | type | free tier |
|---|------|----------|------|-----------|
| 1 | [Krea AI](#1-krea-ai) | image gen | web | yes |
| 2 | [ComfyUI](#2-comfyui) | image workflows | open-source | always free |
| 3 | [Hailuo MiniMax](#3-hailuo-minimax) | video gen | web | yes |
| 4 | [Suno v4](#4-suno-v4) | music gen | web | 50 credits/day |
| 5 | [Cartesia](#5-cartesia) | voice / TTS | API | yes |
| 6 | [OpenVoice](#6-openvoice) | voice cloning | open-source | always free |
| 7 | [Aider](#7-aider) | coding | open-source | always free |
| 8 | [OpenHands](#8-openhands) | coding agent | open-source | always free |
| 9 | [Exo](#9-exo) | distributed inference | open-source | always free |
| 10 | [Open WebUI](#10-open-webui) | local ChatGPT | open-source | always free |

---

## 1. Krea AI

[krea.ai](https://krea.ai)

**What it does.** Real-time image generation. You sketch
with a mouse or upload a rough composition, and Krea
regenerates the image in milliseconds as you draw. There's
also enhance, upscale, and video generation behind a
single account.

**Why it's underground.** Midjourney has the marketing
budget. Krea is what designers actually use when they need
art-directed control instead of "type 4 words and pray".

**What it replaces.**
- Midjourney ($10-30/mo)
- the iterative "generate → tweak prompt → regenerate"
  loop

**Setup.**
1. krea.ai → sign up with Google
2. New project → Realtime canvas
3. Draw something rough; the AI tracks your strokes

**Pros.** Genuine real-time. Excellent on-stream demo.
Strong enhance/upscale.

**Cons.** Free tier is meaningfully limited; paid is
~$10/mo for serious use.

---

## 2. ComfyUI

[github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) · 60K stars

**What it does.** Node-based image generation workflow
engine. You wire up models, prompts, samplers, refiners,
upscalers, control nets, and any combination of them into
a graph. The output is whatever pipeline you imagine —
including the exact one Midjourney runs behind the scenes.

**Why it's underground.** Looks intimidating. Once you
have a working graph, you never go back to a prompt box.

**What it replaces.**
- Midjourney for advanced users
- the entire SD WebUI ecosystem
- paid image API services

**Setup.**
```bash
git clone https://github.com/comfyanonymous/ComfyUI
cd ComfyUI
pip install -r requirements.txt
python main.py
```
Browser opens on `localhost:8188`. Download SDXL or FLUX
weights to `models/checkpoints/`.

**Pros.** Limitless control. Huge community of pre-built
workflows you can import as JSON.

**Cons.** Steep first hour. Needs a real GPU (or a Mac
with 16GB+ RAM) for serious models.

---

## 3. Hailuo MiniMax

[hailuoai.video](https://hailuoai.video)

**What it does.** Video generation from a single prompt or
an image. Character consistency across multiple shots —
something Sora still struggles with. Free credits daily.

**Why it's underground.** Sora hogged the headlines.
Hailuo is Chinese, ships fast, and the output is
competitive — especially on character continuity.

**What it replaces.**
- Sora ($20/mo, limited access)
- Runway Gen-3 ($15+/mo)
- Kling for some workloads

**Setup.**
1. hailuoai.video → sign up (Google works)
2. Pick: text-to-video, image-to-video, or subject reference
3. Type prompt; generate

**Pros.** Free credits are real. Character consistency is
the best in the free-tier category. Multiple aspect ratios.

**Cons.** 6-second clips on free tier. Watermark.

---

## 4. Suno v4

[suno.com](https://suno.com)

**What it does.** Generates a full song — vocals, lyrics,
instrumentation — from a short prompt or your own lyrics.
v4 quality is past the "this is clearly AI" threshold.

**Why it's underground.** Music is the least-covered
modality in tech twitter, despite being arguably the most
fun to mess with.

**What it replaces.**
- royalty-free music subscriptions ($20+/mo)
- a producer for jingles, intros, demo tracks

**Setup.**
1. suno.com → sign up
2. Create → describe a song or paste lyrics
3. Pick style / mood / genre

Free tier: 50 credits/day (~10 songs).

**Pros.** Output is shockingly listenable. Custom lyrics
mode gives full control.

**Cons.** Free tier songs are publicly indexable. Pay
to keep them private.

---

## 5. Cartesia

[cartesia.ai](https://cartesia.ai)

**What it does.** Voice synthesis (TTS) with 90ms latency.
Currently the fastest realtime TTS on the market — fast
enough for live voice agents that don't feel robotic.

**Why it's underground.** ElevenLabs eats the spotlight.
Cartesia is what voice-agent builders quietly switch to
when latency matters more than vocal celebrity cloning.

**What it replaces.**
- ElevenLabs ($5+/mo, slower)
- OpenAI TTS for latency-critical apps

**Setup.**
1. cartesia.ai → sign up
2. API Keys → Create
3. Use OpenAI-compatible client or their SDK:
```python
from cartesia import Cartesia
client = Cartesia(api_key="...")
audio = client.tts.bytes(model_id="sonic", transcript="hi")
```

**Pros.** 90ms is a different category. Voice quality is
solid.

**Cons.** Smaller voice library than ElevenLabs.

---

## 6. OpenVoice

[github.com/myshell-ai/OpenVoice](https://github.com/myshell-ai/OpenVoice) · 30K stars

**What it does.** Open-source voice cloning. Feed it a
10-second audio sample; it clones the speaker's voice with
accent, tone, and emotion. Runs fully local.

**Why it's underground.** ElevenLabs cloning costs $5+/mo
and lives in their cloud. OpenVoice runs on your laptop
with no terms-of-service to worry about.

**What it replaces.**
- ElevenLabs cloning tier
- cloud TTS services for privacy-sensitive use cases

**Setup.**
```bash
git clone https://github.com/myshell-ai/OpenVoice
cd OpenVoice
pip install -r requirements.txt
```
Follow the inference example in `demo_part1.ipynb`. Needs
a 10-second `.wav` of the target speaker.

**Pros.** Fully offline. Cross-lingual cloning works.
Apache 2.0 license.

**Cons.** Setup is jankier than a SaaS. Quality slightly
below ElevenLabs.

---

## 7. Aider

[github.com/Aider-AI/aider](https://github.com/Aider-AI/aider) · 35K stars

**What it does.** AI pair programmer that runs in your
terminal and is aware of git. You type a task in plain
English; Aider reads the relevant files, makes the edit,
and creates a git commit. Every AI change is one revert
away.

**Why it's underground.** Lives in CLI. No flashy UI. The
people who use it tend not to post about it.

**What it replaces.**
- Cursor / Copilot for terminal-native devs
- the "AI broke my repo, how do i undo it" panic

**Setup.**
```bash
pip install aider-chat
cd ~/your/repo
aider --model deepseek/deepseek-coder
```
Set `OPENAI_API_KEY` or `OPENROUTER_API_KEY` first.

**Pros.** Auto-commits per change. Repo-map keeps it
oriented. Works with any model.

**Cons.** Terminal-only. No autocomplete.

---

## 8. OpenHands

[github.com/All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands) · 60K stars · ex-OpenDevin

**What it does.** Autonomous agent that runs in a sandboxed
Docker container, can drive a browser, execute code, and
read its own errors. You give it a goal; it tries, fails,
adjusts, retries.

**Why it's underground.** Devin coverage hogged the
spotlight. OpenHands is the open-source equivalent.

**What it replaces.**
- Devin ($500/mo)
- contractor work for small webapps and scraping tasks

**Setup.**
```bash
docker run -it --pull=always \
  -e SANDBOX_RUNTIME_CONTAINER_IMAGE=docker.all-hands.dev/all-hands-ai/runtime:0.30-nikolaik \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -p 3000:3000 --add-host host.docker.internal:host-gateway \
  --name openhands-app docker.all-hands.dev/all-hands-ai/openhands:0.30
```
Open `localhost:3000`. Add your API key in the UI.

**Pros.** Real browser access. Real autonomy. Token usage
is reasonable.

**Cons.** Heavy to run locally; best on a dedicated
machine.

---

## 9. Exo

[github.com/exo-explore/exo](https://github.com/exo-explore/exo) · 18K stars

**What it does.** Runs a single LLM across multiple devices
on the same network. Your M3 Mac + your M1 Air + your old
iPhone become one inference cluster.

**Why it's underground.** Only project on this list that
changes what's possible on a $0 hardware budget. Everyone
who tries it gets quietly hooked.

**What it replaces.**
- a $5K GPU box
- RunPod rental for big models

**Setup.**
```bash
git clone https://github.com/exo-explore/exo.git
cd exo
pip install -e .
exo
```
Run the same command on every device on the LAN. Exo
discovers and connects them automatically.

**Pros.** Llama 3.1 70B across home devices. Privacy. No
internet after model download.

**Cons.** Throughput bounded by slowest device.

---

## 10. Open WebUI

[github.com/open-webui/open-webui](https://github.com/open-webui/open-webui) · 88K stars

**What it does.** Self-hosted ChatGPT clone for your Ollama
(or any OpenAI-compatible endpoint). Multi-user, RAG,
custom models, image gen integration. The most-starred LLM
UI on GitHub.

**Why it's underground.** Most people default to
claude.ai / chatgpt.com and never realize they can self-
host a multi-user UI for the cost of electricity.

**What it replaces.**
- ChatGPT Plus ($20/mo) for households or teams
- Slack ChatGPT integrations ($25/mo per seat)

**Setup.**
```bash
docker run -d -p 3000:8080 --add-host host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data --name open-webui --restart always \
  ghcr.io/open-webui/open-webui:main
```
Open `localhost:3000`, point it at Ollama or any provider.

**Pros.** Polished UI. Built-in RAG. Family/team friendly.

**Cons.** Setup assumes Docker comfort.

---

## the stack i actually run

most days:
- **Krea** + **ComfyUI** for art direction
- **Hailuo** for short video drafts; **Suno** for music
- **Cartesia** for any voice agent (low-latency)
- **Aider** in the terminal, **OpenHands** for autonomous tasks
- **Open WebUI** as the household ChatGPT, **Exo** under it
  for big-model runs

monthly cost: ~$15 (electricity + a few paid tiers).
equivalent commercial stack: $300+/mo.

---

## about this list

curated by [@seelffff](https://x.com/seelffff).
i build and test AI tools in public.

if a tool earned its spot, the list owes it a fair entry.
if i missed one — open an issue.

> star ⭐ this repo to follow updates. refreshed every
> quarter.
