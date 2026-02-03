# VidSkin
AI-powered video object recoloring
Below is a **ready-to-paste task** for an AI coder (or Cursor/Claude), designed to build a **simple MVP web app**:

* You upload **base video** + **shirt mask video**
* Pick a **color**
* Server runs **FFmpeg recolor**
* App shows a player
* Render happens **once** per (base+mask+color), then video can be played many times (cached)

No logos. No After Effects on server.

---

## Task: Build “Shirt Recolor Video” MVP (Upload → Choose Color → Render Once → Play)

### Goal

Create a minimal web app where I can:

1. Upload two files:

   * **base video** (`base.mp4`) – original footage
   * **mask video** (`mask.mp4`) – black/white matte where **white = shirt**, black = everything else
2. Choose a target **shirt color** (hex input like `#1E90FF`)
3. Click **Generate**
4. Server generates a recolored output video using **FFmpeg**
5. App shows a video player for the output
6. The same output can be played multiple times without re-rendering (**cache by hash**)

### Tech constraints

* Use **Node.js + Express** (no React; plain HTML + minimal JS is fine)
* Use **FFmpeg** installed on the server (assume available in PATH)
* Use local disk storage for MVP (`/uploads`, `/outputs`)
* Must work on Windows and Linux (use `child_process.spawn`, not shell-specific syntax)

### UI requirements (simple)

Single page:

* File input: Base video
* File input: Mask video
* Color picker or hex input
* Button: “Generate”
* Status text: uploading / rendering / done
* Video player shows result
* Button: “Generate again with new color” (should re-render only if color differs)

### Back-end behavior

#### Endpoints

1. `POST /api/upload-and-render`

   * multipart form-data: `base`, `mask`, `color`
   * Returns JSON: `{ jobId, outputUrl, cached: boolean }`

2. `GET /outputs/:file`

   * Serves rendered MP4 files

#### Caching logic (must)

* Compute a stable hash from:

  * base file bytes (or SHA256 of uploaded base)
  * mask file bytes (or SHA256 of uploaded mask)
  * color string
* Output filename = `${hash}.mp4`
* If output already exists → return cached without rendering

#### Validation

* Reject if color is not valid hex
* Reject if files missing
* After upload, verify base and mask match resolution/fps/duration using `ffprobe`

  * If mismatch, return a clear error message: “Mask must match base (same fps/resolution/duration).”

### FFmpeg recolor pipeline (required)

Use FFmpeg filter_complex that:

* Preserves wrinkles/shading by multiplying the chosen color with a grayscale shading map from the base video
* Uses the mask as alpha
* Overlays recolored shirt back on base

Use this filter (adjust only if needed for compatibility):

**Concept:**

* `shade` = grayscale of base
* `color` = solid chosen color at video resolution (grayscale or RGB)
* `colorShaded` = multiply(color, shade) → preserves lighting
* Apply `mask` as alpha (`alphamerge`)
* Overlay on base

Implementation details:

* Output: H.264 MP4 (`libx264`, `yuv420p`, `crf 20`)
* Copy audio from base if exists
* If mask appears inverted (shirt black), provide an option `invertMask=true` later, but for MVP assume correct mask.

### Project structure

* `/server`

  * `index.js` (Express app)
  * `render.js` (ffmpeg + ffprobe helpers)
  * `storage.js` (hashing + paths)
* `/public`

  * `index.html`
  * `app.js` (fetch + upload + progress)
  * `style.css` (minimal)

### Implementation requirements

* Use `multer` for uploads
* Use `crypto` for hashing
* Use `fluent-ffmpeg` OR direct `spawn` calls (preferred: direct spawn for predictability)
* Provide clear console logs: start render, ffmpeg args, completion, time taken
* Handle concurrent renders safely:

  * If two requests with same hash arrive simultaneously, only render once (simple file lock using `.lock` file is fine)

### Acceptance criteria

* I can run:

  * `npm install`
  * `npm start`
* Open `http://localhost:3000`
* Upload base + mask + pick color
* Get an output video and play it
* Repeating the same inputs returns instantly (`cached: true`)
* Changing only color produces a new output mp4

### Deliverables

* Full working code with README
* Example curl command to test endpoint
* Notes on installing FFmpeg if missing

---

