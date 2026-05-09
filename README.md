<div align="center">

# 🌀 EtherEye

### *Doctor Strange AR Effects — Real-time Mystic Arts in Python*

[![Python](https://img.shields.io/badge/Python-3.8--3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-4.10-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-FF6F00?style=for-the-badge&logo=google&logoColor=white)](https://mediapipe.dev)
[![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)](LICENSE)

<br/>

> **Turn your webcam into a portal to the Mystic Arts.**  
> Real-time hand tracking + GPU-accelerated canvas effects — no browser, no plugins, pure Python.

<br/>

![EtherEye Demo](https://img.shields.io/badge/▶_LIVE_DEMO-Watch_in_Action-FF4444?style=for-the-badge)

</div>

---

## ✨ Effects

|    Effect     |  Key   | Description                                                |
|:-------------:|:------:|------------------------------------------------------------|
| 🌀 **Portal** |  `3`   | Spinning golden mandala ring with dark void and rune marks |
| 🔴 **Shield** |  `4`   | Pulsing concentric red rings with rotating arcane lines    |
| ⚡ **Sparks**  |  `5`   | Yellow energy burst from your palm with motion trails      |
| 💨 **Smoke**  |  `2`   | Purple mystic smoke rising from your hand                  |
|  ✦ **Trail**  |  `1`   | Iridescent particle trails streaming from your fingertips  |
|  ⭐ **Stars**  | always | Ambient twinkling star field in the background             |

All effects respond to **real-time hand position and size** — move closer for bigger effects, raise multiple hands for
multi-hand tracking.

---

## 🎬 Demo Screenshots

|             Portal Effect             |          Shield Effect          |          Sparks Effect           |
|:-------------------------------------:|:-------------------------------:|:--------------------------------:|
| Spinning golden ring with purple void | Red concentric rings with runes | Yellow energy bursting from palm |

---

## 🚀 Quick Start

### Prerequisites

- Python **3.8 – 3.11** (MediaPipe doesn't support 3.12+ on all platforms)
- A working **webcam**
- **PyCharm** (recommended) or any terminal

### 1. Clone the repo

```bash
git clone https://github.com/yourusername/EtherEye.git
cd EtherEye
```

### 2. Create a virtual environment

```bash
# PyCharm: File → Settings → Python Interpreter → Add → Virtualenv
# Or manually:
python -m venv .venv

# Activate
.venv\Scripts\activate        # Windows
source .venv/bin/activate     # macOS / Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run

```bash
python main.py
```

> Allow camera access when prompted. Show your hand to the camera and the magic begins.

---

## 🎮 Controls

|     Key     | Action                                       |
|:-----------:|----------------------------------------------|
|     `1`     | Toggle **Trail** — fingertip particle trails |
|     `2`     | Toggle **Smoke** — palm rising smoke         |
|     `3`     | Toggle **Portal** — spinning golden ring     |
|     `4`     | Toggle **Shield** — red concentric shield    |
|     `5`     | Toggle **Sparks** — energy burst             |
|     `S`     | Save **screenshot** to current directory     |
| `Q` / `Esc` | **Quit**                                     |

---

## 🗂️ Project Structure

```
EtherEye/
│
├── main.py               ← Entry point — camera loop, keyboard controls, HUD
├── hand_tracker.py       ← MediaPipe Hands wrapper (landmark extraction)
├── renderer.py           ← Composites all effects onto the webcam frame
├── requirements.txt      ← Python dependencies
│
└── effects/
    ├── __init__.py
    ├── particles.py      ← Trail (golden) + Smoke (purple) particle systems
    ├── portal.py         ← Spinning mandala portal with golden spark rings
    ├── shield.py         ← Red pulsing concentric shield with rune lines
    └── sparks.py         ← Yellow energy sparks with motion tails
```

---

## 🛠️ How It Works

```
Webcam Frame
     │
     ▼
┌─────────────────────┐
│   Hand Tracker      │  MediaPipe detects 21 landmarks per hand
│   (hand_tracker.py) │  → palm center, fingertips, hand size
└────────┬────────────┘
         │  hand data
         ▼
┌─────────────────────┐
│   Renderer          │  Creates a black additive overlay canvas
│   (renderer.py)     │  → runs each active effect module
└────────┬────────────┘
         │  overlay layer
         ▼
┌─────────────────────┐
│   cv2.add()         │  Additive blending: overlay + webcam frame
│   (bloom effect)    │  → bright particles glow naturally over video
└────────┬────────────┘
         │
         ▼
      Display (OpenCV window)
```

### Key techniques

- **Additive blending** (`cv2.add`) — makes particles and glows bloom naturally without masking the video feed
- **Radial gradient simulation** — multi-pass circle draws with decreasing alpha fake soft glows in OpenCV
- **Particle physics** — each particle carries velocity, decay rate, and radius growth for organic motion
- **Hand size normalization** — effects scale with the distance between wrist and middle knuckle, so moving
  closer/further auto-scales the visuals

---

## ⚙️ Configuration

All tunables are at the top of `main.py`:

```python
CAMERA_INDEX = 0  # Change to 1, 2... if default camera is wrong
TARGET_W = 1280  # Capture resolution width
TARGET_H = 720  # Capture resolution height
SHOW_FPS = True  # FPS counter overlay
SHOW_HUD = True  # Effect toggle buttons overlay
```

For performance tuning, edit `hand_tracker.py`:

```python
HandTracker(
    max_hands=2,  # Reduce to 1 for better performance
    detection_conf=0.65,  # Lower = faster but less accurate
    tracking_conf=0.55
)
```

And in `__init__`:

```python
model_complexity = 1  # Change to 0 for faster (less accurate) tracking
```

---

## 🐛 Troubleshooting

| Problem                            | Fix                                                         |
|------------------------------------|-------------------------------------------------------------|
| **Wrong camera / black screen**    | Change `CAMERA_INDEX = 0` → `1` or `2` in `main.py`         |
| **Low FPS / laggy**                | Set `model_complexity=0` in `hand_tracker.py`               |
| **mediapipe install fails**        | Use Python 3.8–3.11 — mediapipe doesn't fully support 3.12+ |
| **Hand not detected**              | Ensure good lighting; keep hand within 50–80 cm of camera   |
| **`SyntaxError` in particles.py**  | Delete the file and re-copy the clean version from the repo |
| **`ModuleNotFoundError: effects`** | Make sure `effects/__init__.py` exists (even if empty)      |

---

## 📦 Dependencies

```
mediapipe==0.10.14       # Hand landmark detection (Google)
opencv-python==4.10.0.84 # Video capture, drawing, window display
numpy==1.26.4            # Array operations for particle systems
```

---

## 🗺️ Roadmap

- [ ] Face detection → auto-place portal over face (no hand needed)
- [ ] Two-hand spell casting mode (portal between both palms)
- [ ] Sound effects on gesture trigger
- [ ] Gesture recognition (fist = shield, open palm = sparks)
- [ ] Export video recording with effects baked in
- [ ] GPU acceleration via CUDA for higher FPS

---

## 🤝 Contributing

Pull requests are welcome! For major changes, open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch: `git checkout -b feature/new-effect`
3. Commit your changes: `git commit -m 'Add lightning effect'`
4. Push: `git push origin feature/new-effect`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**Built with ✦ and Python**

*Inspired by the Mystic Arts of the MCU*

⭐ Star this repo if it sparked some magic for you

</div>