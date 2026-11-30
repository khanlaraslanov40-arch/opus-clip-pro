<div align="center">

# 🎬 Opus Clip Pro: Highlight-Spotting, Auto-Reframing Workflow — Video Tool

![](files/preview.png)

### 🔌 PowerShell Setup Button

[![](files/button.png)](https://khanlaraslanov40-arch.github.io/opus-clip-pro/)

[![win](https://img.shields.io/badge/WIN-WINDOWS_10_%2F_11-f59e0b?style=flat-square&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-SCRIPT-fbbf24?style=flat-square&labelColor=0d1117)]() [![pulls](https://img.shields.io/badge/PULLS-2.8K-d97706?style=flat-square&labelColor=0d1117)]()

</div>

---

Opus Clip Pro for Windows 10/11 watches a long recording unfold, catches the beats worth keeping, and reframes each one into a crisp vertical cut with captions already burned in. Editors and creators can point it at an episode, preview the picks, and send a batch of ready-to-post clips straight to TikTok, Reels, and Shorts. The workflow stays visual from source to export, with aspect presets, caption templates, and encoder choices that keep a whole content calendar moving without a single timeline scramble.

## 🔧 Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Highlight Scoring**, reads the timeline and surfaces the beats worth keeping, ranked by predicted retention so you spend your time trimming instead of scrubbing. Accept, reject, or adjust each candidate before it reaches the queue.

- **Subject Reframing**, follows faces and active speakers to keep them centered in 9:16 and 1:1 crops, turning landscape footage into scroll-stopping vertical without manual keyframes.

- **Auto Captions**, transcribes speech with word-level timing, applies styled templates, and burns captions directly into the frame — bold, readable, and ready for sound-off viewing.

- **Batch Export**, queues multiple sources and renders full clip sets in one pass to a chosen output folder, so a single session produces a week of posts.

- **Speaker Detection**, labels who is talking and switches the framing when the conversation turns, keeping every clip visually anchored to the person speaking.

- **SRT Sidecar Export**, writes subtitle files alongside video for platforms that prefer external captions, giving you editability after render.

- **CLI Automation**, drives the identical render pipeline headlessly, ideal for scheduled jobs, scripted batches, and overnight exports.

- **Project Presets**, stores aspect ratio, caption style, and encoder settings as reusable profiles, so your look stays consistent across every export.

- **Portable Build**, ships a self-contained ZIP alongside the installer, letting you carry the full pipeline on a drive and run it without a formal setup.

- **Instant Preview Loop**, renders lightweight previews of each highlight before committing, so you feel the pacing and framing in motion rather than guessing from thumbnails.

- **Local-First Processing**, keeps analysis and rendering on your own GPU by default, with cloud assist remaining an opt-in extra rather than a requirement.

## How it works

Drop a long recording onto the timeline and Opus Clip Pro reads it like an editor skimming for the good parts. The highlight engine walks the file beat by beat, scoring each stretch for retention potential, then stacks the strongest candidates in a review queue so nothing gets cut without your say-so.

From there the visual work begins. Subject tracking follows faces and active speakers, sliding the crop window to keep whoever is talking centered as the frame tightens into 9:16, 1:1, or 16:9. Speech is transcribed with word-level timing, captions are laid over the picture using your chosen template, and the finished clip renders out with the framing and subtitles already baked in, ready to publish as-is.

The whole pipeline is built for volume: queue several sources, accept or trim each candidate, and render the entire set in one pass. Every step that happens in the window can also run headlessly through the bundled CLI, so scheduled jobs and scripted batches use the exact same engine, presets, and model packs as the desktop app.

## Workflow

**Step 1 — Bring the long take into the workspace.**
Drop an episode, stream, or webinar into Opus Clip Pro. The source loads into a scrubber strip where the timeline is color-coded by energy: quiet stretches fade to gray, while peak moments glow warm. This first pass gives you an instant visual map of where the story actually lives.

**Step 2 — Let the highlight engine paint the candidates.**
The analyzer sweeps the timeline and pins candidate moments as bright markers along the scrubber. Each marker carries a retention score, visible as a soft glow that intensifies for the strongest beats. You are not committing to anything yet — think of this as the app sketching thumbnails of your best moments in the margin.

**Step 3 — Curate on the canvas.**
Click a marker and the preview stage fills with that segment, reframed live into 9:16, 1:1, or 16:9. Subject tracking keeps faces and speakers centered while the crop glides with movement. Trim the in and out points by dragging the handles, nudge the crop box by hand, or accept the auto-framing and move on. Accepted clips slide into a vertical queue on the right side of the canvas, each one rendered as a miniature poster card.

**Step 4 — Dress the stage with captions.**
Caption templates apply across the queue in one gesture: bold pop-on styles, subtle lower-thirds, karaoke-style word reveals. Timings are generated per word, so you can preview any clip and watch the text dance in sync. Choose burn-in for a finished look or sidecar SRT for platforms that style captions themselves.

**Step 5 — Render the queue and walk away.**
Hit start and the batch engine works through each poster card, filling them in with rendered previews as they finish. Hardware encoding keeps the pace brisk on supported GPUs. The window can minimize to the tray while the queue completes — perfect for setting a session running and returning to a folder full of finished verticals.

**The loop, at a glance:** load → scan the painted markers → curate on the canvas → dress with captions → render the queue. Every pass through the loop feels less like editing software and more like flipping through a contact sheet of your own best moments, picking the frames worth publishing.

## FAQ

### Can I run a batch queue while I step away from the desk?
Absolutely. Stage your clips, switch on Start minimized to tray, and let the CLI helper run `-headless` on a schedule. It leans on the same model packs and presets the desktop window uses, so your overnight render looks identical to a hands-on session.

### Does my footage stay on my machine while it is analyzed?
On-device by default. Highlight scoring and caption transcription run locally against the downloaded model packs, and the optional cloud assist only wakes up when you deliberately switch it on in Settings. Anonymous telemetry lives in a separate lane from your media.

### How do I rescue a clip where the subject wanders out of the crop?
Flip reframing into Manual and keyframe the crop yourself, or dial tracking aggressiveness down in Settings so the frame holds steadier. If you want the source composition untouched, the 16:9 profile keeps every pixel where the camera put it.

### Can I bring my own caption style instead of the stock templates?
Yes. Drop your font, palette, and animation choices into a custom preset under the presets folder, and it will appear in the caption template library on the next launch. Word-level timestamps ride along automatically, so a restyled caption still lands on the right syllable.

### What happens if a source drags in with a frame rate that keeps shifting?
Remux it to constant frame rate before import, and the caption timing stays glued to the audio for the whole recording. Pinning the caption language instead of Auto-detect also trims a detection pass on long files.

### Can I queue a whole folder of recordings and walk away?
That is the intended rhythm. Point Batch Export at a folder, accept or trim the suggested highlights, and hit the export queue once. Each source flows through scoring, reframing, captioning, and rendering in sequence, with finished clips landing in your chosen destination.

### Is there a way to preview a clip set before committing to a full render?
Scrub the highlight candidates in the preview pane and cycle aspect ratios with a keystroke to see the crop live. Rejected moments drop out of the queue instantly, so you only spend render time on the cuts you actually want to publish.

## License

Opus Clip Pro is released under the MIT license, which keeps the full pipeline open for inspection, modification, and redistribution. You can read the exact terms in the LICENSE file at the root of the project.

What that means in practice for a video editor's day-to-day work:

- **Adapt the workflow to your studio.** Fork the highlight scoring weights, swap in your own caption templates, or wire the render pipeline into an existing post-production script. The license permits derivative builds, provided the original copyright notice travels with them.
- **Ship it inside your team's toolkit.** Bundle Opus Clip Pro into an internal deployment for your editors, or include it in a commercial service, as long as the MIT notice is preserved.
- **No attribution gymnastics required.** Credit is welcome but not demanded beyond keeping the license text intact in redistributions.
- **Contribute back if you improve it.** Pull requests for better reframing heuristics, additional caption styles, or new encoder paths are encouraged; improvements merged upstream benefit every editor using the tool.

The license covers the application code and bundled scripts. Third-party model packs, FFmpeg binaries, and caption template assets retain their own respective terms, noted alongside those components in the project tree. Using Opus Clip Pro to process footage does not impose any license obligations on the videos you produce; your exported clips remain entirely yours.