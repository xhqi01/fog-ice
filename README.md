# fog / ice

A bathroom mirror that has steamed up — or frozen over — in your browser.

Your webcam is the mirror. Breathe at your laptop and the fog clears where your warm breath lands, just like on a real mirror. Pinch your thumb and index finger and draw on the glass with your fingertip; wherever you draw, the fog wipes away and your face shows through. Make a fist and swipe to clear a wide patch, like using your sleeve.

**Live demo:** https://xhqi01.github.io/fog-ice/

> Everything runs locally in the browser. No video, audio or data ever leaves your machine.

---

## How to use

| Gesture / key | What it does |
|---|---|
| Breathe at the mic | Warm breath clears the fog around your mouth |
| Pinch (thumb + index) | Draw / wipe a line in the fog |
| Fist + swipe | Wipe a wide area clear |
| `Space` (hold) | Clear fog as if breathing — for silent demos |
| `C` | Re-fog the whole mirror |
| `S` or the shutter button | Save the current frame as a PNG |
| `M` or the fog / ice switch (top right) | Switch between a fogged mirror and a frozen one |
| `D` | Debug panel: live mic level vs. noise floor, pinch ratio, gesture, fps |
| `Esc` | Back to the start screen |
| **brush** slider (bottom left) | Drawing width, 7–38 px |

## Ice mode

Switch to **ice** and the mirror freezes over, with frost feathers growing in from the edges.

- **Knock with a fist** to crack it: a spider-web crack spreads from where you hit, bigger the harder you knock.
- **Knock the same spot again** and the middle breaks out. The pieces fall off the glass, carrying the ice texture with them. A third knock clears the rest of that crack.
- **Breathe** to slowly melt a patch. Ice is too hard to write on, so pinch-drawing is off in this mode.
- **Click or tap** anywhere to knock without a gesture.
- `C` refreezes the mirror.

A knock is detected as a fist that moves fast and then stops dead, either toward the camera (the hand grows quickly in the frame) or across the glass. If the hand vanishes right after a fast swing, which happens with motion blur or when it gets too close to the lens, that also counts as a hit. The crack and shatter sounds are synthesised with Web Audio; nothing is loaded.

## Run it

It's one HTML file — no build step, no npm, no framework.

Camera and mic access only work on `https://` or `localhost`, so **double-clicking the file (file://) won't work**. Either use the GitHub Pages link above, or serve the folder locally:

```bash
git clone https://github.com/xhqi01/fog-ice.git
cd fog-ice
python3 -m http.server 8000
# open http://localhost:8000/fog.html
```

Works best in Chrome or Edge on a laptop with a built-in camera and mic.

## How it works

Three layers are drawn every frame:

1. **Camera** — mirrored horizontally so it behaves like a real mirror.
2. **Fog** — a hidden offscreen canvas that stores only *how much* fog is at each pixel (its alpha channel). It's never drawn to the screen directly.
3. **Frost** — the camera frame again, blurred, brightened and tinted, then masked by the fog canvas with `globalCompositeOperation = 'destination-in'`. This is what you see as fog.

Erasing never paints white or paints the camera back in. It **subtracts from the fog canvas** with `destination-out`.

Water gathers along the bottom edge of what you draw or wipe and runs down the glass in stop-go drips, cutting a clear trail through the fog.

All smoothing and decay rates were tuned at 60 fps and are converted to elapsed time (`1 − (1 − a)^(dt·60)`), so the feel is the same on a 60 Hz screen, a 120 Hz ProMotion screen, or when frames drop.

Hand and face tracking use [MediaPipe](https://github.com/google/mediapipe) from a CDN, with the versions pinned:

- `@mediapipe/hands@0.4.1675469240`
- `@mediapipe/face_detection@0.4.1646425229`

Frames are fed by one `requestAnimationFrame` loop that calls `hands.send()` only after the previous call has finished. MediaPipe's `camera_utils` is deliberately not used: it calls `getUserMedia` a second time and silently lowers the resolution.

## Things that silently break it

Each of these produces something that looks finished but does nothing:

1. **Browser noise suppression deletes the sound of breathing.** The mic is opened with `echoCancellation`, `noiseSuppression` and `autoGainControl` all set to `false`. On a MacBook's built-in mic this raised the breath peak from 0.017 to 0.075.
2. **The breath threshold floats on the room's noise floor.** The floor drops quickly (5% per frame) and rises very slowly (0.08% per frame). Breath triggers at floor + 0.0025, or at 4× the mic's own idle wobble if that is larger — some laptop mics (especially on Windows) wobble more than 0.0025 with nobody breathing. A breath must last 60 ms, the first 1.5 s only calibrates, and keystrokes are ignored for 300 ms.
3. **Pinch is measured relative to hand size**, with hysteresis (pen down < 0.22, pen up > 0.38), so it works near and far from the camera.
4. **Every pixel size is multiplied by `devicePixelRatio`** (capped at 2), or brushes come out half-size on retina screens.
5. **Errors aren't swallowed.** `'use strict'` is on, and any exception is shown in a red bar on screen.

## Privacy

There is no server. The camera and microphone streams are processed in the page and never uploaded, recorded or stored. Saved PNGs go straight to your downloads folder. The only network requests are for the MediaPipe scripts and model files from jsDelivr.

## License

MIT — see [LICENSE](LICENSE). MediaPipe is © Google, Apache 2.0.
