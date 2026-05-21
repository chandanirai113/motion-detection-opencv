# Motion Detection using OpenCV

A simple real-time motion detection system using your webcam.
The program captures a reference frame at startup, then continuously
compares new frames to detect and highlight any moving objects.

## How it Works

- Converts each frame to grayscale and blurs it to reduce noise
- Compares it with the first (reference) frame using frame differencing
- Highlights moving regions with a green bounding box

## Requirements

- Python 3.x
- OpenCV
- imutils

## Installation

pip install opencv-python imutils

## Usage

python motion_detection.py

- Make sure your webcam is connected
- Keep the frame still for the first 2 seconds (reference frame is captured)
- Press **q** to quit

## Limitations

- Uses a static reference frame — lighting changes or camera movement
  can cause false detections
- Works best in stable lighting conditions

## What I Learned

- Frame differencing for motion detection
- Image preprocessing (grayscale, Gaussian blur, thresholding, dilation)
- Contour detection using OpenCV
