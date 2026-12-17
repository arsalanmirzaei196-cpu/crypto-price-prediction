

# Head & Face-Controlled Mouse (Computer Vision)

A real-time computer vision project in Python that tracks facial movement via webcam to move the mouse cursor, monitors a defined bounding region, and detects facial/eye features.

## Overview
This notebook explores webcam-based face and eye detection using OpenCV Haar Cascades alongside cursor movement control with PyAutoGUI, plus experiments with facial landmark eye-aspect-ratio (EAR) click detection.

## Key Features
- Real-time webcam capture and face detection (`haarcascade_frontalface_default.xml`)
- Eye region detection inside the detected face (`haarcascade_eye.xml`)
- Mapping detected face position to screen coordinates for cursor movement (`pyautogui.moveTo`)
- Boundary box tracking with visual feedback (`Outside the box!` / `No face detected`)
- Clean exit using the `q` key

## Technologies Used
- **Language:** Python (Jupyter Notebook)
- **Libraries:** OpenCV (`cv2`), PyAutoGUI, NumPy, SciPy, dlib *(in experimental EAR cell)*

## How to Run
1. Install dependencies:
   ```bash
   pip install opencv-python pyautogui numpy scipy
