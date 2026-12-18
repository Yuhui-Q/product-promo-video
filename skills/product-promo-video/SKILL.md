---
name: product-promo-video
description: >-
  Guides the agent through a director-led, iterative workflow for creating
  commercial-grade product promo videos (launch videos, feature walkthroughs,
  and brand films) using real product UI, Remotion code animation, MiniMax TTS,
  and Seedance live-action footage—avoiding generic one-click templates. Use
  this skill whenever the user wants to make a product promo video, Product Hunt
  launch video, feature update walkthrough, brand short film, or asks to produce
  a marketing video for a software/app project (产品宣传片、首发片、功能介绍片、
  品牌形象片、Remotion 宣传视频).
---

# Product Promo Video Workflow (Director-Led Iterative Pipeline)

Create commercial-grade product promo videos by combining **real product UI**, **code-driven camera/layout animation (Remotion)**, **natural TTS voiceover (MiniMax)**, and **selective live-action footage (即梦 Seedance 2.5 Flash / 480p)**—iterating round by round like a director rather than forcing screenshots into a generic one-click template.

## Core Principles

1. **Start with a 15–20s pilot, never a full 90s draft**: Validate visual tone, typography, voiceover, and camera continuity on one core workflow first, then expand.
2. **Real UI first, AI video last**: Classify assets into three buckets:
   - *Real UI & native animations* → capture directly from the running app / source code.
   - *Typography, layout & transitions* → control precisely with Remotion code.
   - *Human/lifestyle context* → generate with **Seedance 2.5 Flash** (`seedance_2.5_flash`, `480p`) only when needed (feature walkthroughs and shape brand films need **zero** video generation).
3. **Audio drives the timeline**: Never animate in silence and cram voiceover in later. Always generate real TTS audio first, measure exact word-level timestamps, and lock animation keyframes to speech.
4. **Lock what works, fix one thing per round**: Never regenerate the whole video when one moment feels off. Lock approved visuals/audio and save versioned MP4s for A/B comparison.

## Tool & Role Division

| Stage | Configured Tool & Model | Responsibility |
| --- | --- | --- |
| Visual taste, layout, pacing & camera relay | **AGY CLI — Gemini 4 Neon** *(Pro quota strategy: **Medium** default; **High** only for hard keyframe/compositing/reference breakdowns; **Low** for `HANDOFF.md` & minor tweaks)* | Reference breakdown, 3-column script & static keyframes, camera continuity, Remotion animation polish & visual review |
| Repo inspection, UI capture, scripts | **Codex CLI (`6.2sol`, effort `high`)** | Run app/simulator, inject clean demo data, capture real UI & native animations, call MiniMax & Jimeng CLI scripts, extract audio timestamps |
| Voiceover | **MiniMax (`speech-2.8-hd`)** *(API key loaded from project `.env`)* | A/B voice audition on real script lines, paragraph-level dry vocals, word timestamps |
| Live-action footage | **即梦国内版 (`dreamina-canvas` CLI + `dreamina-canvas-cli` Skill)** — 默认 `--model seedance_2.5_flash --resolution 480p` | Natural lifestyle plates & black-screen device plates for UI compositing |
| Assembly & render | **Remotion** | Frame-accurate composition, captions, 3-track audio export (VO / BGM / SFX) |

---

## Step 0: Pre-Flight Intake (Do Not Skip)

Before writing any video code, confirm these inputs with the user:
1. **Target audience & single core takeaway**: Who watches this, and what is the **one sentence** they must remember?
2. **Video type** (see [Video Types & Narrative Guide](./references/video-types-and-narrative.md)):
   - **Formal Launch Video** (~60–90s): Homepage hero, Product Hunt, cold audience.
   - **Friendly Feature Walkthrough** (~60–90s, zero video-gen cost): Major release, Xiaohongshu / Bilibili / WeChat.
   - **Brand Shape Fast-Cut** (~12s, zero video-gen cost): Everyday objects sharing the logo's silhouette.
   - **Lifestyle Masking Film** (~25–30s): Same-source same-frame foreground masking revealing life scenes.
3. **Channel & specs**: Aspect ratio (`16:9` or `9:16`), language (`zh` / `en`), target duration.
4. **Inputs**: Project directory, website/Logo source files, and 1 reference video (explicitly state *what* to borrow and *what* to ignore).

---

## The 6-Round Production Workflow

Follow these six rounds strictly. Pause for user confirmation at each gate.

### Round 1: Inspect Repo, Inject Clean Demo Data & Capture Real UI
- Do **not** write video/Remotion code yet.
- Run the product (simulator, web app, or HTML harness from real components).
- Inject **clean, public-safe demo data** that tells one coherent story from start to finish (never leak private user data).
- Capture the 3 key states for the 15–20s pilot (e.g., *entry screen → action/search → highlighted result*) plus any native UI animations directly from source code.
- Save to `video-assets/` and classify remaining needs into: *from project* / *code animation* / *AI generation*.
- **Gate**: User confirms screenshots are authentic, crisp, and free of private data.

### Round 2: 3-Column Script & 3 Static Keyframes
- Draft 3 natural, spoken-language lines (no marketing slogans or triple-parallel clichés; follow *situation → click → result*).
- Present a 3-column table: **Voiceover | On-Screen Short Copy (3–5 words max) | Visual Action**.
- Render **3 static keyframes** on one preview sheet before writing any motion code:
  - Lock consistent background color and typography.
  - Keep the **same device** on screen across all 3 frames (`full device → in-page click → zoomed result`).
  - Hide external headline text on the result frame so the viewer reads the real UI.
- Do **not** hardcode seconds yet.
- **Gate**: User approves palette, layout, and continuity across the 3 static frames.

### Round 3: Voiceover Audition, Lock Parameters & Extract Timestamps
- Check MiniMax TTS availability (`speech-2.8-hd`; load credentials from `.env` without printing secrets; see [UI Compositing & Audio Guide](./references/ui-compositing-and-audio.md)).
- Maintain **two text versions**:
  - **Display script** (captions & titles): exact brand spelling (e.g., `Auday`).
  - **TTS script** (sent to API): natural phonetic hint if needed (e.g., `All Day`).
- Generate **A/B dry voice candidates** (no BGM) on the real pilot lines as complete natural paragraphs.
- Return audio files, `voice_id`, `speed`, `pitch`, and measured durations.
- Once the user selects a voice, **lock those parameters permanently** and extract exact word-level timestamps for every UI action (click, type, expand, hold).
- **Gate**: User locks the voice and confirms timestamps.

### Round 4: Render First Playable 15–20s MP4 Pilot
- Assemble the Remotion timeline strictly from the measured audio timestamps:
  - Keep the same device persistent; expand/collapse cards from their original screen coordinates (no "clear canvas per sentence" PPT cuts).
  - Trigger clicks/inputs on the exact spoken word; hold result close-ups for **1.0–1.5s** of reading time.
  - Add captions in a fixed safe zone; omit BGM in this first cut.
- Verify no black frames, clipping, or caption overlap, then deliver the MP4.
- **User 3-Pass Review Checklist**:
  1. *Muted*: Are camera moves smooth and continuous?
  2. *With sound*: Do clicks and transitions land on the spoken cues?
  3. *Shrunk to phone size*: Is there enough time to read the final result text?

### Round 5: Lock Approved Parts, Fix One Issue Per Round
- Translate vague feedback into exact second-level issues (e.g., *"at 8.0s the result cuts away too fast"*).
- Explicitly list **locked elements** (background, font, device framing, voice params) and modify **only** the targeted flaw.
- If pacing feels slow, **cut words and re-record only that paragraph**—never speed up the whole voice track.
- Export as a **new versioned filename** (e.g., `pilot-v2.mp4`) so the user can A/B compare, and add subtle BGM with auto-ducking under speech.

### Round 6: Expand Pilot to Full 60/90s Film & Archive
- Reuse the locked pilot style, palette, voice parameters, and 3-tier camera relay to append the opening hook, remaining 1–2 core evidence segments, and closing download slate.
- For every new narration segment: generate real audio first → measure timestamps → align animation.
- If live-action footage or black-screen UI compositing is needed, follow [UI Compositing & Audio Guide](./references/ui-compositing-and-audio.md) (generate 1 test clip first, watch 0s-to-end before batching).
- **Archive deliverables**: final MP4, Remotion project, and **3 separate audio stems** (`vo-dry`, `bgm`, `sfx`).

---

## Cross-Session / Cross-Model Handoff Protocol

Whenever pausing, switching tools (e.g., Codex CLI `6.2sol high` ↔ AGY CLI `Gemini 4 Neon`), or starting a new session, write or update `video-assets/HANDOFF.md` containing:
1. **Locked version & file path** (e.g., `out/pilot-v3.mp4`).
2. **Locked visual rules** (aspect ratio, background hex, typography, safe zones).
3. **Locked audio parameters** (`model`, `voice_id`, `speed`, `pitch`, display-vs-TTS glossary).
4. **Asset inventory** (directory paths for UI captures, raw plates, audio stems).
5. **Single next action** (exact timestamp and issue to fix next).

---

## Detailed References (Load On Demand)

- [Video Types & Narrative Guide](./references/video-types-and-narrative.md): 5-step launch narrative table, 3-tier camera relay, 4 anti-PPT rules, friendly walkthrough 3-line division, and both brand film techniques.
- [UI Compositing & Audio Guide](./references/ui-compositing-and-audio.md): Black-screen live-action UI compositing (5-step pipeline + Seedance iron rules) and MiniMax TTS engineering details.
- [Prompt Templates & Checklists](./references/prompt-templates.md): Reusable round-by-round prompts, targeted fix prompts, and `HANDOFF.md` template.
