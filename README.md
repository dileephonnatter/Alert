# Alert — Real-Time Contact Threat Detection

Edge AI pipeline that watches a live camera feed, detects people, estimates body pose, and triggers a hardware alarm when **physical contact between two individuals** is detected.

Built for **Raspberry Pi** deployment (CPU-only, low latency) with a full desktop dev path on Windows/macOS/Linux.

## Problem

Traditional CCTV is passive — it records incidents but rarely intervenes in time. Security teams need systems that can:

- Run **on-device** without cloud latency or privacy concerns
- Distinguish **harmless proximity** from **actual physical contact**
- Operate on **affordable edge hardware** (Raspberry Pi + camera module)

Alert addresses this with a lightweight computer-vision stack tuned for real-time inference on constrained devices.

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
│   Camera    │────▶│  YOLOv8n     │────▶│ Person Tracker  │
│ (Pi / USB)  │     │ Person Det.  │     │ (stable IDs)    │
└─────────────┘     └──────────────┘     └────────┬────────┘
                                                  │
                     ┌──────────────┐             ▼
                     │ MediaPipe    │◀── per-person ROI
                     │ Pose Lite    │
                     └──────┬───────┘
                            │
                     ┌──────▼───────┐     ┌──────────────┐
                     │   Threat     │────▶│ GPIO Alarm / │
                     │  Detector    │     │ Console Log  │
                     └──────────────┘     └──────────────┘
```

| Module | Role |
|--------|------|
| `camera_capture.py` | Pi Camera Module (picamera2) or OpenCV USB webcam |
| `yolo_detector.py` | YOLOv8n person detection (COCO class 0) |
| `person_tracker.py` | Greedy nearest-neighbor tracking for stable person IDs |
| `pose_detector.py` | MediaPipe Pose Landmarker Lite (33 keypoints) |
| `pose_tracker.py` | Per-landmark velocity (px/s) for diagnostics |
| `threat_detector.py` | Contact scoring via wrist/torso proximity between pairs |
| `hardware_alarm.py` | Raspberry Pi GPIO buzzer/relay pulse |
| `main.py` | Frame loop, env-based tuning, UI overlay |

### Threat logic

The detector scores **0–10** based on estimated physical contact:

1. Compute body centroids for each tracked person
2. Prune pairs that are obviously far apart
3. Measure minimum wrist-to-wrist / wrist-to-torso distance between pairs
4. Trigger alarm (score 10) when contact distance falls below threshold
5. Fallback to centroid proximity when pose landmarks are occluded

Configurable via environment variables (`THREAT_CONTACT_DIST_PX`, `ALERT_COOLDOWN_S`, etc.).

### Performance optimizations (Pi-friendly)

- Frame downsampling (`FRAME_WIDTH=320`)
- YOLO and pose run on **every Nth frame** with cached detections
- Pose limited to top-K people by confidence
- Headless mode when no display (`HEADLESS=1`)
- Camera buffer size = 1 to reduce latency

## Use cases

- **Schools & campuses** — early warning when altercations escalate to physical contact
- **Healthcare & elder care** — detect patient falls or aggressive interactions in monitored areas
- **Retail & warehouses** — flag unsafe physical confrontations on the floor
- **Smart home / DIY security** — low-cost Pi-based room monitor with audible alert
- **Research & prototyping** — modular pipeline for pose-based behavior analysis

## Quick start

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

Press **q** or **ESC** to quit.

### Raspberry Pi

```bash
export RASPBERRY_PI=1
export USE_PICAMERA=1
export HEADLESS=1
export ALARM_GPIO_PIN=17        # optional buzzer on BCM 17
python main.py
```

### Key environment variables

| Variable | Default (Pi / Desktop) | Description |
|----------|------------------------|-------------|
| `RASPBERRY_PI` | — / — | Enable Pi-optimized defaults |
| `FRAME_WIDTH` | 320 / 640 | Resize incoming frames |
| `YOLO_EVERY_N` | 2 / 1 | Run YOLO every N frames |
| `POSE_EVERY_N` | 3 / 2 | Run pose every N frames |
| `ALARM_GPIO_PIN` | unset | BCM pin for hardware alarm |
| `ALERT_COOLDOWN_S` | 1.0 | Minimum seconds between alarms |

## Requirements

- Python 3.10+
- Webcam or Raspberry Pi Camera Module
- ~2 GB RAM recommended for YOLO + MediaPipe on CPU

## License

MIT — use freely for personal and commercial projects.
