# Script-bank ads: hooks × bodies × CTAs from rough recordings

The shape: a written script bank (many hooks, a few bodies, a few CTAs, a naming scheme such as
`<OFFER>_H12_BA_C1`) read into a recording platform in long rough sessions, with retakes, false
starts and "all right, 53 again" between lines. The deliverable is one finished ad per hook.

## Pull sources in the cloud, not on the user's machine

- When the recordings live on a recording platform with an export API or connector, render
  and download there (full-quality export of each recording's full-length edit, signed URL,
  `curl` into the session scratchpad). A review link usually serves only a low-bitrate
  preview; don't build from it.
- Laptops sleep mid-render. Do all decoding, matting and encoding in the cloud session and
  send only finished files to the user's machine.
- Probe every export. Sessions recorded at 720p come back upscaled to 1080p: same pixel size,
  softer picture. Plan the zoom around the real resolution.
- Don't export a recording that is still processing. An edit made before the platform finished
  ingesting the tracks exports as black video with silent audio, at full length and a
  plausible file size of a few MB. Wait until the platform's own transcript or auto-clips
  exist, then make a **new** edit from the recording and export that. Check every
  download's brightness and loudness before using it.

## Build every piece from word timings, then prove it by ear-proxy

1. Transcribe each recording once with word timestamps (`whisper small.en`,
   `word_timestamps=True`, `condition_on_previous_text=False` so retakes are not merged).
   Read the transcript against the script, line by line, and choose the cleanest take of
   each sentence. The script is the target; the take is what was actually said.
2. Snap each kept range onto the real speech onset and offset from a 10 ms RMS envelope, and
   shorten silences inside a range to about 0.1 s each side. Whisper's word starts drift by a
   few hundred ms, and a long "word" often has a pause folded into it.
3. **Assemble each piece's audio alone and re-transcribe it** before rendering any picture.
   Read that transcript for leaks: a false start whisper merged into the next take, a cut
   phrase that crept back because an edge was extended, a stray word before a restart.
4. Where a cut falls between two words in one breath, the envelope cannot see the boundary.
   Sweep the cut point (four or five 0.1–0.2 s offsets), transcribe each candidate, and pin
   the edge that ends cleanly. Pinned edges skip the snap.
5. Cut lines that break the brief's guardrails even when they are in the take (a ranking or
   results promise, a cost-saving claim). Removing a phrase mid-sentence is fine if the
   sweep shows a clean boundary.

This is how the edit "hears". Say so to the user: the transcript, the envelope and the
re-transcription find stumbles, repeats and dead air. Delivery tone is the gap; an L3 watch
and listen pass (video-qa, needs `GEMINI_API_KEY`) narrows it.

## When the offer changes after the shoot

Recordings outlive offers. When the brief changes (a card requirement dropped, a different
review-call day, a scan replaced by a booking flow):

- Re-read every kept line against the new brief's offer-facts table, and cut each line the
  new terms contradict. Then read the live landing page, which can differ from the brief.
  Build the B-roll from the page the ad actually sends people to.
- Cutting a whole sentence leaves a seam. Re-read the sentence before and after it: "Then
  pick…" after a removed step needs "Then" trimmed off, and sometimes a better clause from
  the same take bridges the gap.
- A term the speaker never said (no card, keep every fix) goes on a graphic over the
  nearest line it fits. Never caption words that weren't spoken.
- Graphics carry the old offer too: calendars, hold or fee panels, day markers. Search the
  graphics code for every old term, not just the transcript.
- Re-transcribe every piece after the recut, and say which hooks or bodies no longer exist
  in a usable form.

## Replacing a room behind a static camera

When the speaker dislikes the room and the camera never moves, a branded backdrop beats any
crop.

**Use a video-matting model first.** Robust Video Matting (resnet50 weights from its GitHub
release; needs torch and torchvision, runs on CPU at about 0.4 s per 1080p frame) beat the
segmenter-plus-plate hybrid below on every edge a reviewer complained about: cap brim, ears,
beard, shoulders. What made it clean:

- Keep one recurrent instance per source recording across all clips of a piece, and settle
  it by running the first frame about six times before rendering.
- Use `downsample_ratio` 0.4 for 1080p. Then choke the alpha, `clip((a − 0.2) / 0.75)` plus a
  1 px erode. Without the choke, its soft rim glows light grey against a dark backdrop.
- Use the model's foreground colours on edge pixels and the source pixels where alpha is
  about 1.
- It is outside code fetched from the internet. Get the user's OK before running it.

**Pick a backdrop that matches the footage's light; don't recolour the person to match the
backdrop.**
- Bright, even, neutral room light on a dark amber room looks pasted. Grading the face warm
  and dark to fit turns the skin yellow, and the reviewer will see it at once.
- A navy gradient with a soft glow, or a bright daylight room, needs no grade.
- Mock the speaker on each candidate before anyone falls for a backdrop: one matted frame per
  option, at the real framing.
- Framing changes how the speaker feels about the take more than the backdrop does. A tight
  crop of close-to-lens footage shows every pore and the lens distortion. Head-and-shoulders
  framing, exposure pulled down a little and some contrast reads as "how I looked yesterday".

The older hybrid, for when no matting model can run:

- MediaPipe `selfie_multiclass_256x256` gives the rough person region. On its own its edges
  halo against a bright wall.
- Build a **clean plate** of the empty room: the per-pixel median of background-only samples
  (person region dilated out) at half resolution. Sample within about ±2 minutes of the
  segment you render. Over a long session the chair and props move, and a whole-session
  plate pulls them back in.
- Edge alpha comes from the difference against the plate, gated by the segmenter's soft
  mask so nothing far from the person survives. Fall back to the segmenter where the plate
  is dark (a TV behind a black cap) or where the plate never saw the wall: keep a
  per-pixel sample count and trust the difference only where it is high.
- Remove spill by unmixing each edge pixel against the plate; skip that where the plate was a
  guess. Smooth the mask over time (an EMA on the raw mask and on the final alpha) so edges do
  not shimmer.
- Normalise framing per recording: measure the cap or head top and the face centre from the
  mask, then scale and offset so the head lands at the same output y and the chest reaches
  the bottom edge.
- Check stills at full size, cropped on the ears, shoulders and hands. Halos and stray
  patches of room hide at 540 px.

## Shape of the render

- Render each reusable piece once (body, bridge, CTA, each hook) as silent mezzanine video
  (CRF 16) plus a WAV from the same EDL, sharing one frame grid (`round(dur × fps)` per clip).
  The final step concatenates pieces per ad, runs two-pass loudnorm (-14 LUFS) and encodes
  the upload copy once. Set loudnorm's ceiling to -2.0 dBTP to deliver at or under
  -1.5 dBTP: the AAC encode overshoots by ~0.3 dB, so a -1.5 ceiling measures -1.2 to -1.4
  in the delivered file. Measure the delivered MP4, not the WAV.
- Full-screen website cutaways also hide body jump cuts. Anchor each one to a source word
  time and map it through the EDL. An anchor that falls in a trimmed gap moves to the next
  kept clip.
- Blur live third-party data in captures. A search box that autocompletes real businesses
  has no demo mode, so blur the suggestion list and never submit the form.
- Memory: a full-frame float RGBA layer at 1080×1920 is 33 MB. Generate cutaway frames
  lazily; a list of 70 per cutaway, times three workers, kills the session.

## Reading off a script: look-downs, tight gaps, the space above the head

A speaker reading a script bank tips their **head** down at the end of almost every line to
read the next one. Their eyes mostly don't move, so an eye-gaze blendshape misses it and head
pitch catches it. Reviewers notice it at every cut.

- Measure head pitch per frame (a face-landmark transform matrix, 12 fps is enough) relative to
  the speaker's own median pose. Flag ≥ about 6° down for 4+ frames. Verify the threshold on a
  contact sheet of frames around the cuts before trusting it.
- For each kept clip:
  - **Silent** look-down at the head or tail: cut it.
  - Look-down **under speech**, ≤ 0.3 s: hold the last head-up frame while the audio finishes.
  - Longer look-downs: cover them with a full-screen visual for at least 1 s, merging covers
    less than 0.8 s apart. Audio is never cut to hide a look.
- A cover must tell the same part of the story as the line under it, never a random
  rotation.
  - If a split graphic is already running, that graphic takes over the whole screen.
  - Otherwise, map the words said to the matching visual. For example, "contract" → the
    no-card/no-contract card, "per location" → the price card, "lead sites" → the cost-per-job
    build, "AI/Google trust" → the referral graphic, "photos/profile" → the page's what-we-fix
    section.
- If covers exceed roughly a quarter of a piece, schedule a re-record rather than papering
  over it.
- Trim inter-word gaps longer than 0.2 s down to about 0.07 s of air on each side.
- Keep the speaker the same size and position all the way through. Use the empty band above
  the head every second:
  - the hook text during the hook;
  - an offer headline by default;
  - during examples, the split graphic cropped to its content, fitted above the cap and
    fading into the backdrop behind it, instead of shrinking the speaker into a bottom half.
- When the only CTA take ends on a dead offer ("…and run your scan"), don't end on a
  truncated "Tap below". Search all takes for another complete CTA sentence that is still
  true of the current funnel, in the same look, and check its head pitch.
- Two renderers in parallel on a 4-core box fight over torch threads and run about 6× slower
  than one at a time.

## Delivering a batch for review

- Put the batch in a cloud folder per batch, alongside a "read first" notes doc. The doc lists
  each file's hook, body and CTA, what was cut and why, and the lines trimming can't fix,
  which are re-record candidates. Don't silently stitch around a bad read; flag it.
- The Drive connector caps an upload at about 7 MB. Upload a two-pass 540×960 review copy
  (bitrate = 6.4 MB × 8 / duration, minus 64 kbps for audio) and hand over the full-quality
  upload files directly.
- Give every scene type a turn: full-frame speaker on the hook, split screens (graphic on top
  with the speaker below) on the body's claims and numbers, and full-screen site moments on the
  scan and the CTA. A single backdrop for 90 s reads as monotone, even when it's clean.

## A storyline track instead of pop-ups

Reviewers reject a body where the speaker's face fills the frame for a minute with small cards
blinking on and off over it ("flickering", "popping up all the time"). Build the body as a
**storyline**: one track of beats in output seconds, each beat either the speaker, a
full-screen generated clip, or a full-screen animated scene, timed to the words.

- Walk the viewer through the script's own story: search → not in the top 3 → no calls → why →
  what we fix → the offer. Each beat holds for 2–6 s; no beat flashes for under a second.
- The speaker appears for a few anchor lines (the turn, the promise, the offer), ideally
  20–30% of the body. Track the face share per piece, and break any face run over ~15 s with
  a beat.
- Every generated clip shows **the buyer's world**. When the ad sells to business owners,
  that means operators: owner at his shop desk, tech in the van, dispatch office, the
  business phone ringing. It does not mean a homeowner on the couch or under the sink. Audit
  every clip's frames against the target market before the render, not after the reviewer
  notices.
- Trade or vertical variants put the trade into everything visible: the typed search, the
  hook graphic before it, and the clips. A plumbing-only shot (a sink leak) inside an HVAC
  version is a visible error.
- **Video models cannot write on-screen text.** A generated phone, laptop or sign shows
  glyph soup that reviewers read as "some foreign language". When a screen's words matter
  (an incoming "New lead" call, a dashboard, a search result), generate the shot as a still
  with a text-capable image model (Nano Banana class, ~$0.07 per 2K image). Put the exact
  strings in quotes in the prompt and tailor them to each trade ("Furnace replacement" for
  HVAC, "Termite inspection" for pest). Then animate the still yourself: a slow eased
  push-in toward the screen, plus two short low-amplitude shakes for a buzzing phone. Don't
  use image-to-video, which re-warps the text. Read every screen in a contact sheet before
  wiring the clips in.
- A long title in a fixed-width scene can wrap to three lines and hide behind the next
  element. Check every variant's title frame, set `text-wrap: balance`, and shorten the
  title when it still wraps. Scene caches keyed on parameters but not on the template must
  be cleared whenever the template changes.
- Re-rendering a 70 s body to fix one 5 s beat costs ~40 min. Re-render only the changed
  frame ranges and copy every other frame from the previous file; the edit, audio and
  frame count stay identical.

## Handheld (phone-camera) variants

- Multi-camera sessions export as a side-by-side grid (e.g. two 1920×2160 panels in a 4K
  frame). Crop the panel you need, and find the face per take, since a side camera often
  frames the face at its panel edge, where a 9:16 crop clips it. A small punch-in (~1.1×)
  on the phone camera reads as natural handheld coverage. Reviewers call 1.25× and up "too
  zoomed in".
- A single-phone recording is already 9:16. Use the full frame; don't crop for safety.
- Pair handheld bodies with native-style text: white rounded boxes, black text, over the
  live picture, not the studio title style.
- Per-trade openers ("Search <trade> near me and look at the map", read once per trade) are
  separate short pieces joined to one shared body rendered once. Join at a beat boundary,
  so the cut lands on a scene change.

## Transcription and waiting in the background

- Transcribe only the ranges you need (whisper on ranges, not whole 20-minute files) when
  CPU is shared with renders. Re-transcribe a snippet on its own when whisper's timings in a
  region turn to garbage. It drops or smears words after a long pause.
- Wait on **process IDs**, never on `pgrep -f "<command text>"`. A waiter's own command line
  contains that text, so it matches itself and waits forever.
- Headless-browser scene renders fail transiently under load. Retry a scene twice before
  failing the piece.
