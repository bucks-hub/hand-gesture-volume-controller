# Hand Gesture Volume Controller

## Description
Controls system audio volume in real time using hand gestures detected via webcam. Measures the distance between the thumb tip and index fingertip, maps it to the system volume range, and applies the change live. A visual volume bar is overlaid on screen. Built on a reusable `handDetector` class powered by MediaPipe.

## ⚠️ Platform Notice
**This project is Windows-only.** It uses `pycaw` and `comtypes` to interface with the Windows Core Audio API. It will not run on macOS or Linux without replacing the audio control libraries.

## How It Works
1. Detects hand landmarks in real time using MediaPipe via `HandTrackingModule`
2. Calculates Euclidean distance between thumb tip (landmark 4) and index tip (landmark 8)
3. Maps the distance range `[50–300px]` to the system volume range using `numpy.interp()`
4. Sets the master volume level via `pycaw`
5. Renders a live volume bar and percentage overlay on screen

## Installation
```bash
git clone https://github.com/bucks-hub/hand-gesture-volume-controller
cd hand-gesture-volume-controller
pip install -r requirements.txt
```

## Usage
```python
python VolumeControl.py
```

Pinch thumb and index finger together to lower volume. Spread them apart to increase it. A green circle appears at the midpoint when fingers are close together (mute zone).

The `HandTrackingModule` can also be used independently:

```python
import HandTrackingModule as htm

detector = htm.handDetector(detectionCon=0.7)
img = detector.findHands(img)
lmList = detector.findPosition(img, draw=False)
# lmList[4]  -> thumb tip coords
# lmList[8]  -> index tip coords
```

## Files
- `VolumeControl.py` — Main script: gesture detection, volume mapping, visual overlay
- `HandTrackingModule.py` — Reusable `handDetector` class wrapping MediaPipe Hands (cross-platform)

## Requirements
- Python 3.7+
- Windows OS
- opencv-python
- mediapipe
- numpy
- pycaw
- comtypes

## License
MIT License

## Notes
- `HandTrackingModule.py` is cross-platform and reusable in any MediaPipe hand-tracking project
- To adapt for macOS, replace `pycaw` with `osascript` or `pyobjc`; for Linux use `pulsectl` or `amixer`
