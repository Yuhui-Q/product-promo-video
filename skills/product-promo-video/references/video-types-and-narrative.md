# Video Types & Narrative Guide

Choose the format that matches the distribution channel and audience familiarity before scripting.

---

## 1. Formal Product Launch Video (~60–90s)
**Best for**: Homepage hero, Product Hunt, X/Twitter launch, cold audiences.

### Opening Hook Formula (First 4 Seconds)
Never open with black-background slogan slides. Combine the pain-point question and real product in the **same shot**:
1. Overlay a relatable question over a real-life shot (e.g., *"The best AI recording device?"*).
2. Reveal the real device immediately (*"You might already be wearing it."*).
3. Show a finger tap starting the core action and hold the active state for **1.5s** so the viewer sees it working before transitioning.

### 5-Step Viewer Question Table (Anti-"Feature Laundry List")
Do not walk through the codebase menu by menu. Structure the story by the **order of a stranger's doubts**:

| Beat | Viewer's Question | Visual Proof | Takeaway |
| --- | --- | --- | --- |
| 1. Hook | Why keep watching? | Live-action pain point + immediate real device tap | Solves a real problem with zero friction |
| 2. Daily Use | Is it effortless in real life? | Background/ambient operation syncing automatically | Works passively without babysitting |
| 3. Organization | What happens to the data? | Persistent device stepping through raw record → highlights → summary | Turns messy input into clarity |
| 4. Trust / Evidence | Why should I believe the output? | **One concrete case** drilling into citations / raw evidence | Every AI claim traces back to real proof |
| 5. CTA | Where do I get it? | Device stays on screen → privacy/pricing note → logo & download | Clear trust and next step |

### Two Fatal Pitfalls & Fixes
1. **Pitfall: Feature Laundry List** → Pick **one resonant concrete case** and link recording, context, search, and AI output into a single evidence chain. Never drop the intermediate raw-evidence step just to save 15 seconds—viewers need to see the raw source to trust the summary.
2. **Pitfall: Chopped-Up UI Strips** → Never crop the UI into floating horizontal strips for speed. Always enforce the **3-Tier Camera Relay**:
   - **Tier 1 (Full Device)**: Show full device frame + bottom nav so strangers build spatial orientation.
   - **Tier 2 (In-Page Click)**: Show a subtle tap indicator on the real button, then push the camera in following the click.
   - **Tier 3 (Result Close-Up)**: Stop completely steady for **1.0–1.5s** on the key conclusion/number/quote.

### 4 Anti-PPT Rules for Remotion Layout
Why AI videos look like slideshows: *clearing the entire canvas after every sentence*. Fix it with:
1. **Stable background**: Keep a clean neutral base (e.g., warm white) and let the UI carry the color; transition smoothly to dark mode only for a distinct deep-dive section.
2. **Persistent device & coordinate continuity**: Expand detail cards directly from their original screen coordinates, collapse them back into the phone, and glide the same device into the next beat.
3. **Minimal external copy**: Keep outside text to one ultra-short topic cue; let viewers read details inside the zoomed UI. Reserve a fixed caption safe zone.
4. **Fix micro-jitter by merging layers**: If a shot twitches, check whether parent and child containers animate scale/translate simultaneously and consolidate them.

### Live-Action Restraint
Live-action clips exist only to establish context in **1–2 seconds** (e.g., café chat, office, commute). The moment the viewer recognizes the scene, cut or composite directly into real product operation—never spend 30 seconds on cinematic backstory.

---

## 2. Friendly Feature Walkthrough (~60–90s, Zero Video-Gen Cost)
**Best for**: Major version updates, Xiaohongshu, Bilibili, WeChat articles, community demos.

### Rules
1. **Product appears at 0.0s**: Delete all "Hi everyone", thank-you notes, and table-of-contents slides. Social feeds drop off within 3 seconds.
2. **Human speech over keynote slogans**: Ban abstract hype (*"redefining the experience"*, triple-parallel slogans). Write every beat as: **concrete situation → where you tap → what appears on screen**.
   - *Tip*: Transcribe a casual voice note of the founder explaining the app to a friend and have the AI match that exact cadence.
3. **3-Line Division of Labor** (never duplicate full voiceover onto screen):
   - **Voiceover**: Full conversational context.
   - **On-screen headline**: 3–5 words max highlighting the hook; **hide it completely** when zooming into results.
   - **Real UI**: Performs the exact tap/result synced to spoken keywords.

---

## 3. Brand Film Type A: Recognize Brand Shape in Everyday Objects (~12s, Zero Video-Gen Cost)
**Best for**: High-recall social shorts without explaining features.

Instead of mocking up the logo printed onto mugs/hats/walls, find **everyday physical objects that naturally share the logo's geometry** (e.g., four staggered vertical bars → book spines, equalizer bars, candles, folding screens).

### 2-Step Execution
1. **Extract geometry & test 3 contrasting materials**: Describe the logo's silhouette in plain words; generate 3 static still images with contrasting materials (paper, light, wood/stone). Verify:
   - Each image looks like a completely natural real-world object (no forced distortion).
   - The core geometric silhouette aligns to the **same center coordinates** and consistent lighting/tone across all images.
2. **Beat-synced Remotion fast-cut (4 phases)**:
   - *Establish silhouette*: 1–2 clearest shots with slight push/pull.
   - *Fast-cut alternation*: Rapidly alternate everyday objects and brand graphics with locked center alignment.
   - *Decelerate to product*: Slow the cut rate and reveal the real device on brand color.
   - *Resolve on icon*: Land on the App icon + download CTA on the final musical accent.

---

## 4. Brand Film Type B: Same-Source Same-Frame Masking Lifestyle Film (~25–30s)
**Best for**: Communicating emotional brand atmosphere ("preserving lived moments").

Avoid split-screen dual videos (viewers' eyes don't know where to look). Instead, use **spatial opening via code masks**:
1. **Generate ordinary single-shot lifestyle clips** (café, walk, dinner, fireworks).
2. **Layer architecture in Remotion**:
   - *Mid layer*: Brand-shaped vertical window masks whose expansion speed is controlled by code.
   - *Foreground layer*: Subject + table/desk masked out in front of the windows so the environment opens behind them.
3. **Strict Same-Source Same-Frame rule**: Foreground cutout and masked background **must** come from the exact same video frame to prevent ghosting or edge drift.
4. **Morph closing**: On the final shot, narrow the background windows in time with the music until they collapse into the brand logo bars, transitioning into the App icon.
