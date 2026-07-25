# 呪術廻戦 CURSED TECHNIQUE
### *Bend cursed energy with nothing but your bare hands*

```
　 　 　 　 　 　 　 呪　力　全　開
```

> *"Throughout Heaven and Earth, I alone am the honored one."*

---

## 👁️ About This Technique

This is a **real-time hand-tracking sorcery simulator**. Your webcam becomes a scrying lens, your hand signs become incantations, and a live particle-based cursed energy field reacts instantly to the technique you form — rendered in **three.js** with cinematic bloom, camera shake, and a film-grain overlay for that anime-battle atmosphere.

Powered by **MediaPipe Hands** for gesture detection and **three.js (`EffectComposer` + `UnrealBloomPass`)** for the glowing particle domain itself.

---

## 🔮 Techniques & Hand Signs

| Hand Sign | Technique Activated | Visual Signature |
|-----------|---------------------|-------------------|
| ✌️ Index finger up, rest down | **Reverse Cursed Technique: Red** | Red spiral galaxy burst |
| ✌️ Index + middle up, others down | **Domain Expansion: Infinite Void** | Blue sphere with a white ring core |
| 🤏 Pinch (thumb + index touching) | **Secret Technique: Hollow Purple** | Violet dense sphere, fast dual-axis spin |
| 🖐️ All four fingers up | **Domain Expansion: Malevolent Shrine** | Red shrine structure, camera locks upright, screen shake |
| ✊ Neutral / no clear sign | **Neutral State** | Calm faint outer shell, slow idle rotation |

The on-screen title, glow color, bloom intensity, and particle formation all shift live depending on which sign is held.

---

## 📜 Scroll Contents (Folder Structure)

```
jjk_cursed_technique/
├── index.html          # The full incantation — HTML, CSS, and JS in one file
├── package-lock.json    # Empty lockfile (no npm packages actually required)
```

> This app loads **three.js** and **MediaPipe Hands** entirely from CDN via an import map — no `npm install` needed.

---

## 🕯️ Setup Instructions

**1. Unseal the scroll** — unzip the project folder.

**2. Open the cursed gate (local server)** — browsers block camera access on `file://` pages, so serve it locally:

```bash
# Mac / Linux
python3 -m http.server 8000

# Windows
py -m http.server 8000
```

**3. Enter the domain** — open your browser to:

```
http://localhost:8000/index.html
```

**4. Grant camera access** when prompted — a sorcerer needs their Six Eyes (webcam) active.

---

## ⚔️ Controls Summary

| Action | Result |
|--------|--------|
| Hold a recognized hand sign | Corresponding technique activates |
| Change hand sign | Particle field smoothly morphs to the new technique |
| Drop your hand / no sign detected | Returns to Neutral State |
| Hold **Malevolent Shrine** sign | Camera locks upright and shakes for dramatic effect |

---

## 🛠️ Requirements

- A modern browser with WebGL support (Chrome / Edge / Firefox recommended)
- A working webcam
- Python 3 **or** Node.js (to run a local server)
- Internet connection (three.js + MediaPipe load from CDN)

---

## 🧿 Troubleshooting

| Problem | Fix |
|---------|-----|
| Black screen, no particles | Check the browser console for WebGL errors; ensure your GPU/browser supports WebGL |
| No camera feed | Confirm you're on `localhost`, not opening the file directly |
| Camera permission blocked | Check the camera icon in your browser's address bar |
| Techniques won't trigger | Ensure good lighting and hold your hand sign clearly in frame |
| `python3` not recognized | Try `python` or `py` instead |

---

## 🏯 Credits

Built with:
- [MediaPipe Hands](https://developers.google.com/mediapipe) — hand sign detection
- [three.js](https://threejs.org/) — particle rendering & post-processing bloom

*This work is an unofficial fan project inspired by Jujutsu Kaisen and is not affiliated with or endorsed by its creators or publishers.*
