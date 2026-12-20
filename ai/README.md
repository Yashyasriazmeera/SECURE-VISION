# Secure Vision: Next Generation Security Surveillance with AI-Enabled Facial Recognition

## Overview
A Python Flask-based web app for live video surveillance leveraging AI facial recognition (OpenCV + face_recognition).

## Prerequisites
- Python 3.7+
- Webcam or camera

## Setup

```bash
git clone <your-repo-url>
cd secure-vision
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Usage
- Open [http://localhost:5000](http://localhost:5000) in your browser.
- The app shows live video. Recognized faces are labeled.
- Extend `ai/facial_recognition.py` with your own known face images and encodings!

## Features
- Live video streaming
- Real-time facial recognition
- Modular AI logic for easy extension

## Security & Next Steps
- Add authentication for system access
- Store logs of recognized events
- Configure alerts/notifications
- Deploy on edge devices or cloud

## License
MIT