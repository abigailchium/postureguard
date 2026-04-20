# Posture Guard

Real-time posture detection web app that runs entirely in your browser. Uses your webcam + MediaPipe Pose to detect slouching, trains a personalized classifier with TensorFlow.js, and blares an alarm until you sit up straight.

No backend, no build step, no install. Open `index.html` in Chrome and it works.

## How It Works

1. **Collect** — Label samples of your own good and bad posture via webcam
2. **Train** — A neural network trains in-browser on your labeled data
3. **Monitor** — Real-time inference every 500ms; alarm fires when you slouch

The model focuses on two biomechanical signals:
- **Ear-to-shoulder distance** — ears dropping toward shoulders indicates slouching
- **Face-to-screen closeness** — inter-ear/eye distance ratio grows as you lean in

All features are normalized by shoulder width, so it works at any camera distance.

### Session Calibration

Every time you reopen the app, it asks for 5 new good + 5 new bad posture samples before retraining. The model keeps improving across sessions and adapts to changes in your setup (chair, camera angle, lighting).

## Quick Start

```bash
git clone https://github.com/YOUR_USERNAME/posture-guard.git
cd posture-guard
open index.html   # or just double-click it
```

Grant camera permission when prompted.

### First Session
1. Go to **Collect Data** — take 20+ good and 20+ bad posture samples
2. Click **Train Model** — wait for training to complete (~10 seconds)
3. Click **Start Monitoring** — sit up straight (green), slouch (alarm)

### Returning Sessions
The calibration overlay appears automatically — take 5 quick samples of each, retrain, and go.

## Project Structure

```
posture-guard/
├── index.html          # Single-page app with 3 views + calibration overlay
├── style.css           # Dark theme, responsive layout, alarm animations
├── js/
│   ├── camera.js       # Webcam access via getUserMedia
│   ├── pose.js         # MediaPipe Pose + biomechanical feature extraction
│   ├── data.js         # IndexedDB storage for labeled pose samples
│   ├── model.js        # TensorFlow.js binary classifier (train/save/predict)
│   ├── alarm.js        # Web Audio API siren alarm
│   └── app.js          # Main controller: views, calibration, monitoring loop
└── README.md
```

## Tech Stack

- **[MediaPipe Pose](https://google.github.io/mediapipe/solutions/pose.html)** — 33 body landmarks from webcam frames
- **[TensorFlow.js](https://www.tensorflow.org/js)** — in-browser neural network training & inference
- **IndexedDB** — persistent local storage for samples and trained model
- **Web Audio API** — alarm sound generation (no audio files needed)
- **Vanilla JS** — no framework, no bundler, no dependencies to install

All libraries load via CDN at runtime.

## Feature Engineering

Instead of feeding all 132 raw landmark values, the model uses 13 engineered features focused on posture-relevant measurements:

| Feature | What it captures |
|---------|-----------------|
| Ear-shoulder vertical distance (L/R) | Slouch — ears drop toward shoulders |
| Ear-shoulder depth distance (L/R) | Forward head posture |
| Nose-to-shoulder vertical | Overall head drop |
| Nose depth vs shoulders | Leaning toward screen |
| Inter-ear / shoulder width | Face proximity ratio |
| Inter-eye / shoulder width | Face proximity ratio |
| Nose Z depth | Direct camera distance |
| Ear-shoulder lateral offset (L/R) | Head centering |
| Head tilt | Left-right tilt |
| Shoulder width | Scale reference |

## Browser Support

Tested on Chrome and Edge (desktop). Requires webcam access and WebGL for TensorFlow.js.

## License

MIT
