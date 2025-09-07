
# 🧍 Object & People Detection with YOLOv8 + MediaPipe Pose

This project combines **YOLOv8** (Ultralytics) for object detection and **MediaPipe Pose** for human pose estimation.  
You can process saved videos or run real-time webcam detection. This README file is provided as a ready-to-use Markdown file.

---

## 🚀 Features
- **YOLOv8 (Ultralytics)** — object detection (people, vehicles, etc.).  
- **MediaPipe Pose** — human pose estimation and landmark drawing.  
- Supports **video file processing** and **live webcam** mode.  
- Progress bar for video processing (optional).  
- FPS overlay for webcam mode.

---

## 📦 Requirements

Create and activate a virtual environment, then install dependencies.

### Create virtual environment
On Windows (PowerShell):
```
python -m venv venv
venv\Scripts\Activate
```

On Linux / macOS:
```
python -m venv venv
source venv/bin/activate
```

### Install dependencies
Option A — install from `requirements.txt`:
```
pip install -r requirements.txt
```

Option B — install manually:
```
pip install opencv-python mediapipe ultralytics numpy tqdm
```

> **Note:** MediaPipe works best on Python 3.9–3.11. If you are on Python 3.12+ and encounter install errors, consider using Python 3.11.

---

## ▶️ Usage

### 1) Process a video file (`main.py`)
Place your input video in the project folder (example: `sample_video.mp4`) and run:
```
python main.py
```
- Input file: `sample_video.mp4` (or change path in `main.py`)  
- Output file: `yolo.mp4` (created in the current folder)

If you want a progress bar during processing, install `tqdm` and the code will show progress.

### 2) Live webcam (`live_cam.py`)
Run the webcam script:
```
python live_cam.py
```
- Press `q` to quit the window.  
- An FPS counter is shown on-screen.

---

## ⚙️ Notes & Troubleshooting

- On first run, models will be downloaded automatically:
  - `yolov8n.pt` (Ultralytics default small model)
  - `pose_landmark_heavy.tflite` (MediaPipe)
- If you see `SyntaxWarning: invalid escape sequence` on Windows paths, use raw strings or forward slashes:
  ```python
  input_video = r"D:\Projects\object and people detection\sample_video.mp4"
  # or
  input_video = "D:/Projects/object and people detection/sample_video.mp4"
  ```
- If `ModuleNotFoundError: No module named 'mediapipe'` occurs, ensure your virtual environment is active and run:
  ```
  pip install mediapipe
  ```
- If PowerShell complains when executing a local script name (e.g. `live_cam.py`), run it with:
  ```
  python .\live_cam.py
  ```

---

## 📂 Suggested Project Structure

```
object-people-detection/
├─ main.py          # Process a saved video file and save output
├─ live_cam.py      # Run real-time webcam detection
├─ requirements.txt # (optional) pin dependencies
├─ README.md        # This file
└─ sample_video.mp4 # (optional) sample input
```

---

## 🔮 Future Improvements
- Add a CLI interface (e.g. `--input`, `--webcam`, `--output`) using `argparse` or `typer`.  
- Add ability to save webcam output to file.  
- Add config file to choose YOLO model, MediaPipe complexity, and drawing colors.

---

## 📌 Credits
- YOLOv8 — Ultralytics (https://github.com/ultralytics/ultralytics)  
- MediaPipe — Google (https://github.com/google/mediapipe)

---

