# 赛博打人 · Sakura Punch 🥊

A browser-based AR punching game powered by MediaPipe hand-tracking. No downloads, no installation — open the HTML file in Chrome and punch away.

---

## What It Does

Your webcam detects your hand in real time. A pixel-art character wanders around the screen. Move your index finger to hit them. The character has 100 HP and reacts to every punch with a hit animation and screen shake.

**Tech used:**
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) — real-time hand landmark detection
- Canvas 2D API — game rendering
- Vanilla HTML/CSS/JS — no framework, no build step

---

## How to Run

1. Clone or download this repo
2. Open `DEMO_ultimate.html` in **Chrome** (required for webcam access)
3. Allow camera permission when prompted
4. Wait for "Loading Assets..." to disappear
5. Move your hand in front of the camera — your index finger is the weapon

> **Note:** Must be run from a local server or `file://` in Chrome. Safari may block webcam access on file:// — use `npx serve .` if needed.

---

## Files

| File | Description |
|------|-------------|
| `DEMO_ultimate.html` | Main game (final version) |
| `trump_pixel.png` | Character sprite (normal state) |
| `trump_pixel_pain.png` | Character sprite (hit state) |
| `pixel_fist_demo.png` | Fist weapon sprite |

---

## Controls

| Action | Effect |
|--------|--------|
| Move index finger onto character | Deal 15 damage |
| Hit HP to 0 | Win screen appears |

---

## Credits

Built as a fun side project. Pixel sprites drawn by hand. Game loop runs at camera framerate (~30fps).

---

*Feel free to swap out the character sprites with any 150×150px PNG of your choosing.*
