# 🐯 TigerSense AI

**Real-time tiger detection, counting and health screening using YOLOv8**

TigerSense AI is a wildlife monitoring system for forest departments in India. It detects tigers in images and video, counts them per frame, and is designed to flag visible health concerns for early veterinary review.

> Submitted to International Hackathon 5.0 (Round 1), Domain 1: Open Challenge Solutions.

---

## 📌 Problem Statement

Tigers and other endangered species in India are still monitored through manual surveys, pugmark tracking and hand-sorting of camera-trap images. These methods are slow, error-prone and cannot run around the clock. Poaching, injuries and illness are noticed late, and remote reserves lack real-time alerts.

## 🎯 Objective

Build an automated system that detects and counts tigers from camera-trap and drone footage, screens them for visible health signs, and alerts rangers and vets early.

## 🚦 Project Status

| Feature | Status |
|---|---|
| Tiger detection (YOLOv8) | ✅ Working prototype |
| Tiger counting per frame | ✅ Working |
| FastAPI detection endpoint | ✅ Included (`app.py`) |
| Dashboard UI design | ✅ Designed (Stitch / Figma) |
| Health screening (injured / emaciated) | 🔄 Planned, needs a vet-labelled dataset |
| Other species and scratch marks | 🔄 Planned |
| Individual tiger ID (stripe patterns) | 🔄 Planned |
| Edge deployment (Jetson Nano) | 🔄 Planned |

Health output is a **screening aid, not a diagnosis**. It always requires vet review.

## ✨ Features

- Detects tigers in images and video with bounding boxes and confidence scores
- Counts tigers per frame and reports the maximum seen in a clip
- REST API (`/detect`) for integration with a web dashboard
- Dashboard design: live monitoring, analytics, health monitor, map view, alerts
- Planned two-stage pipeline: detect the tiger, then run a health check on its crop

## 🏗️ Architecture

```
Camera trap / Drone video
        ↓
YOLOv8 tiger detection
        ↓
Per-frame count
        ↓
Health check on tiger crop (planned)
        ↓
FastAPI backend (/detect)
        ↓
TigerSense dashboard
        ↓
Alerts to rangers and vets
```

More detail is in [`docs/architecture.md`](docs/architecture.md).

## 🧰 Tech Stack

- **Model:** Ultralytics YOLOv8 (YOLOv8s)
- **Training:** Google Colab (Tesla T4 GPU)
- **Dataset tooling:** Roboflow
- **Backend:** Python, FastAPI, OpenCV, Uvicorn
- **UI design:** Google Stitch, Figma

## 📂 Repository Structure

```
TigerSense-AI/
├── app.py                # FastAPI detection API
├── test_detect.py        # Simple test script
├── requirements.txt      # Python dependencies
├── train.ipynb           # Colab training notebook
├── docs/
│   └── architecture.md   # Design document
├── sample_data/          # Test images and demo video
├── LICENSE
└── README.md
```

## ⚙️ Setup

**1. Clone the repository**
```bash
git clone https://github.com/YOUR_USERNAME/TigerSense-AI.git
cd TigerSense-AI
```

**2. Install dependencies** (Python 3.9 or newer)
```bash
pip install -r requirements.txt
```

**3. Add the trained model**
Place your trained weights file in the project root and name it `best.pt`.
(See "Train your own model" below if you don't have one.)

**4. Run the API**
```bash
uvicorn app:app --reload
```
Open `http://127.0.0.1:8000/docs` to test the `/detect` endpoint.

## 🔐 Environment Variables

| Variable | Purpose |
|---|---|
| `ROBOFLOW_API_KEY` | Needed only to download the dataset for training |

Never commit your real API key. Use a placeholder in notebooks.

## 🏋️ Train Your Own Model

1. Open `train.ipynb` in Google Colab and select a **T4 GPU**.
2. Install tools:
```bash
pip install ultralytics roboflow
```
3. Download the dataset with your own key:
```python
from roboflow import Roboflow
rf = Roboflow(api_key="YOUR_KEY")
project = rf.workspace("ajad").project("tiger-n5ga1")
dataset = project.version(9).download("yolov8")
```
4. Train:
```python
from ultralytics import YOLO
model = YOLO("yolov8s.pt")
model.train(data=f"{dataset.location}/data.yaml", epochs=30, imgsz=640, batch=16)
```
5. Download `runs/detect/train/weights/best.pt` and save a copy to Google Drive.

## 🚀 Usage

**Detect and count tigers in an image (API):**
```bash
curl -X POST "http://127.0.0.1:8000/detect" -F "file=@sample_data/tiger1.jpg"
```
Example response:
```json
{"count": 1, "detections": [{"label": "tiger", "conf": 0.75}]}
```

**Count tigers in a video (Python):**
```python
from ultralytics import YOLO
model = YOLO("best.pt")
counts = [len(r.boxes) for r in model.predict("sample_data/tiger1.mp4", stream=True, conf=0.4)]
print("Max tigers in one frame:", max(counts))
```

**Run the test:**
```bash
python test_detect.py
```

## 📊 Results

| Metric | Value |
|---|---|
| Model | YOLOv8s, 30 epochs, 640×640 |
| Dataset | 1,653 images, 1 class (tiger) |
| mAP50 | *to be measured* |
| Precision | *to be measured* |
| Recall | *to be measured* |

Metrics will be added after running `model.val()` on the held-out test split.

## ⚠️ Limitations

- Counts are **per frame**. The system cannot tell if the same tiger re-enters later, so it does not yet estimate true population.
- The current model detects tigers only. Health screening needs a vet-labelled dataset, which is scarce.
- Health flags cover visible signs only (injury, emaciation, abnormal inactivity) and are not a medical diagnosis.
- Performance may drop in heavy foliage, low light or on unseen locations. Field validation is needed.

## 🗺️ Roadmap

- [ ] Health model (healthy / injured / emaciated) on a curated dataset
- [ ] Additional species (leopard, deer, boar, elephant) and scratch-mark detection
- [ ] Individual tiger identification using stripe patterns
- [ ] Inactivity and gait (limping) detection
- [ ] Full web dashboard connected to the API
- [ ] Edge deployment on Jetson Nano with instant alerts

## 🌍 Impact and SDGs

Supports **SDG 15 (Life on Land)** by protecting threatened species and curbing poaching, and **SDG 13 (Climate Action)** by preserving carbon-storing forest ecosystems.

## 📚 Dataset and Credits

- Dataset: *Tiger Computer Vision Model* by **ajad** on Roboflow Universe, licensed **CC BY 4.0**.
- Model framework: [Ultralytics YOLOv8](https://docs.ultralytics.com).
- Inspired by published research on YOLOv8 wildlife detection, UAV thermal monitoring, livestock health monitoring and zoo behaviour tracking.

## 👤 Author

**Rithush**, Team Lead and Developer
KPR Institute of Engineering and Technology, Coimbatore, Tamil Nadu, India

## 📄 License

Released under the MIT License. See [`LICENSE`](LICENSE).
