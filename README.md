# 🖐️ Gesture-Controlled Screen Brightness Controller

A real-time computer vision project that adjusts your screen brightness using hand gestures — built with **MediaPipe**, **OpenCV**, and **Python**.

## 📸 Demo
Using your webcam, the system tracks your **thumb and index finger**, calculates the distance between them, and maps it to a brightness level from 0 to 100.

- 👆 Fingers close → dim screen  
- ✋ Fingers apart → brighten screen

## 🚀 Tech Stack
- [MediaPipe](https://google.github.io/mediapipe/) – Hand landmark detection  
- [OpenCV](https://opencv.org/) – Image capture and drawing  
- [NumPy](https://numpy.org/) – Interpolation  
- [screen-brightness-control](https://pypi.org/project/screen-brightness-control/) – System brightness adjustment (Windows only)

## 🛠️ Installation

```bash
pip install opencv-python mediapipe screen-brightness-control numpy
⚠️ Works only on Windows systems with a webcam.

▶️ How to Run
python hand_brightness_control.py


- Show your hand to the webcam
- Adjust brightness by changing the distance between thumb and index finger
- Press q to quit
