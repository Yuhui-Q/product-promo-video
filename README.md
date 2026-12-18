# product-promo-video

A director-led, iterative AI agent skill for creating commercial-grade software & app product promo videos—combining **real product UI**, **code-driven camera & layout animation (Remotion)**, **natural TTS voiceover (MiniMax)**, and **selective live-action footage (即梦 Seedance 2.5 Flash)** instead of forcing screenshots into generic one-click templates.

## Core Principles

1. **15–20s Pilot First**: Validate visual tone, typography, voiceover, and camera continuity on one core workflow before expanding to 60–90s.
2. **Real UI First, AI Video Last**: Capture real UI & native animations directly from the running app; drive typography, layout, and camera moves with Remotion code; use Seedance live-action plates only when human/lifestyle context is genuinely needed.
3. **Audio Drives the Timeline**: Generate real MiniMax TTS dry vocals first, extract word-level timestamps, and lock animation keyframes to spoken cues.
4. **Lock What Works, Fix One Thing Per Round**: Export versioned MP4s (`pilot-v1.mp4`, `pilot-v2.mp4`, ...) for A/B comparison without regenerating approved visuals or audio.

## Supported Video Formats

- **Formal Product Launch Video (~60–90s)**: Homepage hero, Product Hunt, cold audiences (5-step viewer question narrative + 3-tier camera relay + 4 anti-PPT rules).
- **Friendly Feature Walkthrough (~60–90s, zero video-gen cost)**: Major releases, Xiaohongshu / Bilibili / WeChat (product at 0.0s, conversational voiceover, 3-line division of labor).
- **Brand Shape Fast-Cut (~12s, zero video-gen cost)**: Everyday physical objects naturally matching the logo silhouette.
- **Lifestyle Masking Film (~25–30s)**: Same-source same-frame foreground cutout and code-driven window masks.

## The 6-Round Production Pipeline

```text
Step 0: Pre-Flight Intake (audience, single takeaway, format, specs, inputs)
  ↓
Round 1: Inspect repo, inject clean demo data, capture 3 authentic UI states [Gate]
  ↓
Round 2: 3-column script + 3 static keyframes on one preview sheet [Gate]
  ↓
Round 3: MiniMax TTS A/B audition, lock voice params & word-level timestamps [Gate]
  ↓
Round 4: Render first playable 15–20s Remotion MP4 pilot (3-pass review)
  ↓
Round 5: Lock approved parts, fix one timestamped issue per round + ducked BGM
  ↓
Round 6: Expand pilot to full 60/90s film & archive (MP4 + Remotion + 3 audio stems)
```

Cross-session and cross-model state (e.g., AGY CLI Gemini 4 Neon ↔ Codex CLI `gpt-6.2-sol`) is preserved via `video-assets/HANDOFF.md`.

## Repository Contents

```text
skills/product-promo-video/
├── SKILL.md                                  # Main workflow & cross-model protocol
└── references/
    ├── video-types-and-narrative.md          # 4 video formats, 3-tier camera relay, anti-PPT rules
    ├── ui-compositing-and-audio.md           # Black-screen UI compositing & MiniMax TTS engineering
    └── prompt-templates.md                   # Reusable round-by-round prompts & HANDOFF.md template
```

## Installation

Install globally with the Skills CLI:
```bash
npx skills add Yuhui-Q/product-promo-video -g
```

Or copy `skills/product-promo-video/` into your agent's skills directory (e.g., `~/.agents/skills/product-promo-video` or `~/.gemini/config/skills/product-promo-video`).

### Recommended Companion Tools
- **Remotion** (timeline assembly & frame-accurate rendering)
- **MiniMax TTS (`speech-2.8-hd`)** (API key loaded from project `.env`)
- **即梦国内版 `dreamina-canvas` CLI** (optional, for live-action / black-screen device plates)

## Usage

Invoke the skill in your agent session:
```text
/product-promo-video <describe your product, target audience, channel, and repo path>
```

## License

[MIT](LICENSE)
