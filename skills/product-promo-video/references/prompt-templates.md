# Prompt Templates & Handoff Checklists

Use or adapt these templates when guiding the user or delegating to subagents/other models.

---

## Round-by-Round Prompts

### Round 1 — Asset Preparation (No Video Code Yet)
> Product repo: `<path>`, Logo: `<path>`, Reference video: `<path>`.
> Target audience: `<audience>`, Channel: `<channel>`, Core single takeaway: `<one sentence>`.
> Specs: `<16:9 / 9:16>`, `<zh / en>`, target `<duration>`.
>
> Before writing any video code, let's build a 15–20s pilot covering one core flow: `<core flow>`.
> 1. Inspect and run the project; inject clean, public-safe demo data (`<example data>`).
> 2. Walk through the real flow and save 3 authentic UI screenshots (`before`, `action/result`, `highlighted detail`) plus any native animations into `video-assets/`.
> 3. Classify remaining assets into: *from project* / *code animation* / *AI generation*.
> 4. Check all captures for private data and present previews for confirmation.

### Round 2 — 3-Column Script & 3 Static Keyframes
> The 3 UI screenshots are confirmed. Draft a 3-column table (`Voiceover | On-Screen Short Copy | Visual Action`) for the 3 spoken lines, and render 3 static keyframes on one comparison sheet.
> Requirements:
> 1. Consistent clean background and typography.
> 2. Keep the same device persistent across all 3 frames (`full device → zoomed action → highlighted result`), not 3 disconnected posters.
> 3. Remove external headline copy on Frame 3 so the viewer reads the real screen content clearly.
> Do not lock timing yet—we will align to measured voiceover duration in Round 3.

### Round 3 — Voiceover A/B Test & Action Timestamps
> Static keyframes approved. Using MiniMax (`speech-2.8-hd`), generate A/B dry voice candidates (no BGM) for the 3 lines as natural paragraphs. Keep exact spelling in the display script and phonetic hints in the TTS script for brand names.
> Return both audio files, exact parameters (`voice_id`, `speed`, `pitch`), and measured durations. Once I pick one, lock those parameters and report exact timestamps (in seconds) for each UI trigger word.

### Round 4 — First Playable 15–20s MP4 Pilot
> Assemble the confirmed UI captures, static layout, locked voiceover, and word timestamps in Remotion to export the first 15–20s MP4 pilot (with captions in a fixed safe zone, no BGM yet).
> Keep the same device continuously on screen; sync clicks/inputs to spoken trigger words; hold the final result close-up for 1.0–1.5s of reading time. Verify no black frames or overlapping captions before delivery.

### Round 5 — Lock & Targeted Single-Issue Fix
> Pilot v1 reviewed. **Lock and do not change**: `<approved elements, e.g., device framing, background, typography, voice params>`.
> **Only fix**: At `<X.Xs>`, `<specific issue, e.g., result cuts away too quickly>`. Give `<+0.8s>` extra hold time by trimming `<Y>`, and hide the top subtitle during the close-up.
> Export as a new version (`pilot-v2.mp4`, keeping `pilot-v1.mp4` for A/B comparison) and add soft BGM with automatic ducking under speech.

### Round 6 — Expand to Full Launch / Walkthrough Video
> The 15s pilot is locked. Expand it into a full `<60/90>s` video by adding the opening hook, `<1–2 remaining core beats>`, and closing CTA.
> 1. Strictly preserve the locked palette, typography, voice params, and `full device → in-page click → result close-up` relay.
> 2. Maintain persistent device/card continuity between beats (no full-canvas PPT resets).
> 3. Generate real audio and measure timestamps for every new segment before animating.
> Archive the final MP4, Remotion project, and 3 separate audio stems (`vo-dry`, `bgm`, `sfx`).

---

## Targeted Fix Prompts

### Fix Chopped-Up UI (Restore 3-Tier Camera Relay)
> This segment crops the UI too aggressively—a first-time viewer can't tell where this lives in the app. Keep the locked voiceover and palette, and rebuild it using `full device → in-page click → result close-up`:
> 1. Show the full device and bottom navigation first.
> 2. Push in only following a real tap on the button/citation.
> 3. Hold steady for 1.0–1.5s on each readable conclusion without flying the device off-screen between beats.

### Fix "Sticker-Like" Screen Compositing
> Keep the plate's motion and lighting unchanged. At `<X.Xs>`, the composited UI overlaps the tapping finger and hides the original glass reflection.
> Modify only the screen composite layer:
> 1. Output an inner-bezel 4-corner marker image for verification (no bezel overlap).
> 2. Smooth the corner tracking trajectory to remove edge jitter.
> 3. Mask the finger crossing the screen during `<start–end>` into a foreground occlusion layer above the UI.
> 4. Switch to `screen` blend mode with subtle edge softness to preserve glass reflections.
> Show zoomed pre-tap / mid-tap / post-tap crops first, then a side-by-side sync video.

### Partial Copy Edit Without Re-Timing Everything
> I shortened Segment `<N>`. Keep the locked `voice_id`, `speed`, and `pitch` unchanged—re-generate **only** Segment `<N>` audio and leave all other segments untouched.
> Report the duration delta and updated trigger-word timestamps, adjust only Segment `<N>` cue points and downstream start offsets (do not speed up the video), and export the transition from Segment `<N-1>` to `<N+1>` for review.

---

## `video-assets/HANDOFF.md` Template

```markdown
# Video Production Handoff

## Project & Goal
- Product / Repo: <path>
- Video Type: <Launch / Friendly Walkthrough / Brand Shape / Lifestyle Mask>
- Audience & Single Takeaway: <one sentence>
- Specs: <16:9 or 9:16> | <zh or en> | <target duration>

## Locked Decisions (Do Not Change Without Asking)
- Current Approved Cut: `<path/to/version.mp4>`
- Visual Palette & Fonts: `<bg hex, accent hex, font family, caption safe zone>`
- Voiceover Params: `model=speech-2.8-hd`, `voice_id=<id>`, `speed=<val>`, `pitch=<val>`
- Display vs. TTS Glossary: `<BrandName -> PhoneticHint>`

## Asset Inventory
- Real UI Captures: `video-assets/ui/`
- Raw Live-Action Plates: `video-assets/plates/`
- Audio Stems: `video-assets/audio/` (`vo-dry`, `bgm`, `sfx`)
- Remotion Project: `<path>`

## Next Single Action
- Timestamp / Scope: `<e.g., 00:08.0–00:10.5>`
- Exact Change: `<one concrete fix>`
```
