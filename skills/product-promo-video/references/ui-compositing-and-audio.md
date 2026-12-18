# UI Compositing & Audio Engineering Guide

## Part 1: Compositing Real Software UI into Live-Action Plates (Black-Screen Method)

Video generation models scramble UI text and icons. To make real dynamic UI look natively embedded under device glass:

### Step A: Generate Clean Black-Screen Plates (即梦国内版 `dreamina-canvas` CLI)
Use the installed `dreamina-canvas-cli` Skill (`dreamina-canvas`, CN distribution) with default **`--model seedance_2.5_flash --resolution 480p`** (即梦 Seedance 2.5 Flash / 480p) for live-action generation. Follow these **5 Iron Rules** for every generation prompt:
1. **Pure black screen**: Explicitly specify that the phone/laptop/watch screen stays pure black (off) with natural glass reflections, no generated UI/text/logos.
2. **Separate the device from moving action**: Keep the device (or wrist/phone) resting steadily on a surface with only subtle breathing micro-motion, while natural actions (gesturing, pouring coffee, talking) happen outside the screen area. This makes corner tracking rock-solid.
3. **Single camera, fixed shot, one simple micro-action**: Never request multi-camera cuts in one prompt (causes duplicated people and face warping).
4. **Reserve negative space in framing**: If titles or UI popups will appear on the right, compose clean negative space on the right upfront.
5. **Audit 0s-to-end before batching**: Generate 1 test clip first. Always watch the full 10–12s clip (never judge by frame 1) to catch mid-clip hand/face artifacts, then trim the cleanest 2–3s segment.

### Step B: 5-Step Code Compositing Pipeline
When compositing the real UI recording/component onto the black-screen plate:
1. **Inner-bezel 4-corner calibration**: Mark the 4 **inner** corners of the active display area (strictly inside metallic bezels) on a clear reference frame and confirm visually with the user before tracking.
2. **Per-frame homography + trajectory smoothing**: Apply perspective warp per frame from tracked corner coordinates, then apply temporal smoothing (low-pass / Savitzky-Golay / Kalman) to eliminate single-frame jitter.
3. **Foreground finger/hand occlusion mask**: For frames where a finger taps or crosses the screen, segment/matte the finger into a foreground mask layer *above* the UI so the finger naturally occludes the screen, revealing the new UI state as the finger lifts.
4. **`screen` (or additive) blend mode for glass reflections**: Never paste UI at 100% normal opacity (it kills real window reflections on the black glass). Use `screen` blending so bright UI elements illuminate while preserving ambient glass glare.
5. **Match lens DOF & grain**: Add subtle edge softness / feathering and slight grain matching the plate's depth of field so vector UI doesn't look razor-sharp and pasted-on.

### Verification Protocol for Compositing
Before rendering the full clip, deliver:
1. A corner-annotation preview image verifying no bezel overlap.
2. Zoomed-in crops of 3 frames: *pre-tap*, *mid-tap (occlusion check)*, and *post-tap (state switch)*.
3. A side-by-side synchronized comparison video (left: raw black-screen plate; right: composited output).

Once the pipeline works on one plate, reuse the exact same dynamic UI component across multiple lighting/angle plates (outdoor, angled desk, sunset, dinner).

---

## Part 2: MiniMax TTS & Audio Timeline Alignment

### API Setup
- Model: MiniMax `speech-2.8-hd` (`https://platform.minimax.io/docs/api-reference/speech-t2a-http`).
- Credentials are stored in `.env` — load them in scripts via `.env` (never hardcode keys in source files or print them in logs).
- Verify available `voice_id`, `speed`, and `pitch` parameters before running auditions.

### 5 Production Rules for Natural Product Voiceover
1. **Audition with real script lines (blind phone test)**: Never pick voices from 5-second generic presets. Test 2+ voices on a 10–15s segment containing your brand name and a real action. Have the user listen blind on phone speakers.
2. **Split Display Script vs. TTS Script**:
   - `display_text`: Rendered in captions and on-screen graphics (preserves exact English brand names & acronyms, e.g., `Auday`).
   - `tts_text`: Sent to MiniMax API (uses natural phonetic spelling where Chinese TTS misreads invented words, e.g., `All Day`).
3. **Synthesize complete natural paragraphs**: Never chop one sentence into fragments stitched with artificial silence—it destroys breath and cadence.
4. **Align UI actions to word-level timestamps**: Extract exact timestamps (seconds) for trigger words (e.g., *"tap once"*, *"add a mark"*, *"find it later"*). Trigger clicks/transitions on those exact timestamps and add a ~0.5s breath pause after dense visual evidence.
5. **Cut words, never speed up audio**: If a draft runs too long (e.g., 158s → 90s), tighten the copy and re-record **only the edited paragraphs** using the locked `voice_id` / `speed` / `pitch`, then shift downstream cue points. Never time-stretch the whole track.

### Audio Track Archiving
Always export and keep **3 independent audio stems** alongside the final MP4:
- `vo-dry` (clean voiceover)
- `bgm` (background music, ducked automatically whenever VO is active)
- `sfx` (subtle tap/transition sounds)
