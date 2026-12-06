<h1 align="center">Vietnamese ID Card Detector</h1>

<p align="center">
  Detect a Vietnamese Citizen ID card (CCCD), locate every field with <b>YOLOv8</b>, and read the text with <b>Tesseract OCR</b> through <b>EmguCV</b> — in a Windows desktop app.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white" alt=".NET 8">
  <img src="https://img.shields.io/badge/C%23-WinForms-239120?logo=csharp&logoColor=white" alt="C# WinForms">
  <img src="https://img.shields.io/badge/EmguCV-4.5.4-5C3EE8?logo=opencv&logoColor=white" alt="EmguCV">
  <img src="https://img.shields.io/badge/YOLOv8-ONNX-00FFFF" alt="YOLOv8 ONNX">
  <img src="https://img.shields.io/badge/OCR-Tesseract%20(vie)-blue" alt="Tesseract">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f2385570-4c51-465e-b8b1-42ace07ad295" width="85%" alt="Recognition result">
</p>

---

## Table of contents

- [About](#about)
- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Training your own models](#training-your-own-models)
- [Usage](#usage)
- [Privacy](#privacy)
- [Limitations & ideas](#limitations--ideas)
- [Project structure](#project-structure)
- [License](#license)

## About

Course project for **Machine Vision** (*Thị giác máy*), Faculty of Mechanical Engineering — **HCMC University of Technology and Education (HCMUTE)**, 2024.

The goal is to automatically extract personal information from a photo of the front side of the chip-based Vietnamese Citizen ID card (*Căn cước công dân gắn chip*) and display it in a form.

<p align="center">
  <img src="https://github.com/user-attachments/assets/41798595-0502-4952-ae60-0e54bc6612b1" width="55%" alt="Start screen">
</p>

## Features

- **Two input modes** — open an image file or capture a frame from the webcam
- **Card detection** — YOLOv8 finds the ID card in the scene and crops it out
- **Field detection** — a second YOLOv8 model locates 11 regions on the card
- **OCR** — each text region is pre-processed and read with Tesseract using the Vietnamese language pack
- **Portrait & QR extraction** — the face photo and QR code are cropped and shown as images
- **Runs fully offline** — no cloud API, everything happens on your machine

## How it works

```mermaid
flowchart LR
    A[Image / Webcam frame] --> B[YOLOv8<br/>detectionCCCD.onnx]
    B -->|crop card| C[YOLOv8<br/>detectionText.onnx]
    C -->|Face, QR| D[Show as images]
    C -->|9 text fields| E[EmguCV pre-processing<br/>Gray → Gaussian blur → Threshold]
    E --> F[Tesseract OCR<br/>vie]
    F --> G[Fill in the form]
```

1. **Card detection** — the first model returns the card's bounding box; the app crops the card from the original image.
2. **Field detection** — the second model runs on the cropped card and returns one box per field.
3. **Pre-processing** — each text crop is converted to grayscale, smoothed with a Gaussian filter and binarised (threshold 90). The ID number is also upscaled ×2 for sharper digits.
4. **OCR** — Tesseract (`vie`, legacy engine) reads each crop; the two address lines are joined into one.

### Detected fields

| Class name in model | Shown in the app as | Output |
|---|---|---|
| `ID` | Số | text |
| `Full name` | Họ và tên | text |
| `Date of birth` | Ngày sinh | text |
| `Sex` | Giới tính | text |
| `Nationality` | Quốc tịch | text |
| `Place of origin` | Quê quán | text |
| `Place of residence 1` + `Place of residence 2` | Địa chỉ | text |
| `Date of expiry` | Ngày hết hạn | text |
| `Face` | — | image |
| `QR` | — | image |

## Tech stack

| Component | Library |
|---|---|
| UI | Windows Forms, .NET 8 |
| Image processing & OCR | [Emgu.CV](https://www.emgu.com) 4.5.4 (OpenCV wrapper with built-in Tesseract) |
| Object detection | [YoloV8](https://www.nuget.org/packages/YoloV8) 4.1.5 (YOLOv8 inference on ONNX Runtime) |
| OCR language data | `tessdata/vie.traineddata` (included) |
| Model training | [Ultralytics YOLOv8](https://docs.ultralytics.com) (Python) |

## Getting started

### Requirements

- Windows 10 / 11
- Visual Studio 2022 with the **.NET desktop development** workload (.NET 8 SDK)
- A webcam (optional)
- Two YOLOv8 detection models in ONNX format — **not included in this repository**, see [Training your own models](#training-your-own-models)

### 1. Clone

```bash
git clone https://github.com/Shuzukochan/VN-ID-Card-Detector-Using-EmguCV-and-YoloV8.git
```

### 2. Add the models

Create a `modelYolo` folder in the project root and put the two ONNX files inside, **using exactly these names**:

```
modelYolo/
├── detectionCCCD.onnx   # finds the whole ID card
└── detectionText.onnx   # finds the 11 fields (class names must match the table above)
```

> `modelYolo/` is listed in `.gitignore`, so your models are never committed.

### 3. Build & run

1. Open `CanCuocCongDanDetect.sln` in Visual Studio.
2. Build with `Ctrl + Shift + B` — NuGet packages are restored automatically.
3. Press `F5` to run.

> [!NOTE]
> The app loads `modelYolo/` and `tessdata/` using the relative path `../../../`, i.e. relative to `bin/Debug/net8.0-windows/`. Run it from Visual Studio, or keep the same folder layout if you launch the `.exe` directly.

## Training your own models

The models used in the demo are not published. You can train your own with [Ultralytics YOLOv8](https://docs.ultralytics.com):

**1. Prepare two datasets** in YOLO format (label them with Roboflow, CVAT, LabelImg, …):

| Model | Images | Classes |
|---|---|---|
| `detectionCCCD` | Photos of ID cards in different backgrounds, angles and lighting | 1 class for the card (any name) |
| `detectionText` | Cropped, upright ID cards | the 11 class names in [Detected fields](#detected-fields) |

Example `data.yaml` for the field model — the **names must match exactly**, the order does not matter:

```yaml
path: datasets/cccd-fields
train: images/train
val: images/val
names:
  0: Face
  1: QR
  2: ID
  3: Full name
  4: Date of birth
  5: Sex
  6: Nationality
  7: Place of origin
  8: Place of residence 1
  9: Place of residence 2
  10: Date of expiry
```

**2. Train and export to ONNX:**

```bash
pip install ultralytics

yolo detect train data=data.yaml model=yolov8n.pt imgsz=640 epochs=100
yolo export model=runs/detect/train/weights/best.pt format=onnx
```

**3. Rename** the exported `best.onnx` to `detectionCCCD.onnx` / `detectionText.onnx` and copy it into `modelYolo/`.

> [!TIP]
> Ultralytics stores the class names inside the ONNX file, and the app looks fields up by name — so as long as the names match, no code change is needed.

## Usage

1. On the start screen, click **Bắt đầu** (Start).
2. Choose an input:
   - **File → Open Picture** — load a `.jpg`, `.jpeg`, `.png` or `.bmp` image, **or**
   - **File → Webcam → Open** to start the camera, then **Tools → Screenshot** to capture a frame.
3. **Tools → Crop** — detect and crop the ID card.
4. **Tools → Reconize** — detect every field, run OCR and fill in the form.
5. **File → Webcam → Close** — stop the camera when done.

**Tips for better results:** keep the card flat and fully in frame, avoid glare on the laminate, and use even lighting.

## Privacy

ID cards contain sensitive personal data. This app processes everything **locally** — no images or text are uploaded anywhere.
If you share screenshots or datasets, blur the ID number, date of birth, address and QR code first.

## Limitations & ideas

**Current limitations**

- Trained for the front side of the chip-based CCCD; other layouts (old 9/12-digit ID, back side) need new training data.
- A single fixed threshold (90) is used for every field, so OCR quality varies with lighting.
- Only the first detected card in an image is processed; tilted cards are not deskewed.
- Each field is read with a fresh Tesseract instance, which is slow.

**Ideas for improvement**

- Perspective correction (deskew) of the card before field detection
- Adaptive / Otsu thresholding per field
- Decode the QR code — it already contains the ID number, name, date of birth, sex, address and issue date
- Post-process OCR output (date format validation, 12-digit ID check)
- Batch processing and export to Excel / JSON

## Project structure

```
CanCuocCongDanDetect.sln
CanCuocCongDanDetect.csproj
Program.cs              # entry point
Home.cs                 # start screen
Detect.cs               # detection, cropping, OCR and webcam logic
Properties/             # resources
Resources/              # logo, cover image
tessdata/
└── vie.traineddata     # Tesseract Vietnamese language data
modelYolo/              # ONNX models (you add these, git-ignored)
```

## License

[MIT](LICENSE.md) © 2024 Shuzuko
