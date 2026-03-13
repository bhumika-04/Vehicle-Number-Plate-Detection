# Vehicle Number Plate Detection and Recognition 🚗

This is my 6th semester group project. We built a system that detects vehicle number plates from images/video and recognizes the text on them using computer vision and deep learning.

---

## What It Does

- Detects number plates from camera feed or images using YOLO
- Crops the detected plate region
- Reads the text on the plate using OCR
- Works with a Raspberry Pi + Arduino setup (IoT integration)

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Object Detection | YOLO (You Only Look Once) |
| Deep Learning | PyTorch |
| Computer Vision | OpenCV |
| OCR | Python OCR libraries |
| IoT Hardware | Raspberry Pi + Arduino |
| Language | Python |

---

## How It Works

1. Camera captures video feed
2. YOLO model detects and localizes the number plate in the frame
3. Detected plate region is cropped and passed to the OCR module
4. OCR reads the alphanumeric text from the plate
5. Result is displayed / logged
6. Raspberry Pi handles the processing, Arduino handles hardware I/O

---

## Project Structure

```
Vehicle-Number-Plate-Detection/
├── detection/          # YOLO-based plate detection
├── recognition/        # OCR for reading plate text
├── iot/                # Arduino + Raspberry Pi code
├── models/             # Trained YOLO weights (not included)
├── dataset/            # Training dataset (not included)
└── main.py             # Main entry point
```

---

## Requirements

```
python 3.8+
torch
opencv-python
numpy
```

---

## Note

This is a **group project** from BTech 6th semester. The full code will be uploaded soon — currently collecting all files from team members.

The hardware part uses:
- **Raspberry Pi** — for running the detection model
- **Arduino** — for triggering actions based on plate recognition (e.g. gate open/close)

---

## Skills / Concepts Used

- Object Detection (YOLO)
- Deep Learning (PyTorch)
- Computer Vision (OpenCV)
- OCR (Optical Character Recognition)
- IoT — Embedded Systems (Raspberry Pi, Arduino)
- Python

---

## Status

> Code upload in progress — will be pushed once received from team. README is up, full code coming soon.

---

**BTech CSE | 6th Semester | Group Project**
