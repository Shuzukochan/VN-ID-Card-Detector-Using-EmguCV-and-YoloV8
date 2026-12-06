# Vietnamese ID Card Detector — EmguCV + YOLOv8

A Windows desktop app that **detects a Vietnamese Citizen ID card (CCCD)** in a photo or webcam frame, **locates each information field** with YOLOv8, and **reads the text** with Tesseract OCR (Vietnamese) through EmguCV.

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-WinForms-239120?logo=csharp&logoColor=white)
![EmguCV](https://img.shields.io/badge/EmguCV-4.5.4-5C3EE8?logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-ONNX-00FFFF)
![License](https://img.shields.io/badge/License-MIT-green)

![Preview](https://github.com/user-attachments/assets/41798595-0502-4952-ae60-0e54bc6612b1)

## Features

- Load an image from disk or capture a frame from the webcam
- Detect and crop the ID card from the background (YOLOv8 model #1)
- Detect 11 regions on the card: face, QR code and 9 text fields (YOLOv8 model #2)
- Pre-process each text region (grayscale → Gaussian blur → binary threshold) and run Tesseract OCR with the Vietnamese language pack
- Show the extracted portrait, QR code and all fields in the form

## How it works

```
Image / Webcam
      │
      ▼
YOLOv8  detectionCCCD.onnx   ──►  crop the ID card
      │
      ▼
YOLOv8  detectionText.onnx   ──►  crop each field (Face, QR, ID, Full name, ...)
      │
      ▼
EmguCV pre-processing (Gray → GaussianBlur → Threshold 90)
      │
      ▼
Tesseract OCR (vie)          ──►  text boxes in the UI
```

### Detected fields

| Class name in model | Shown as |
|---|---|
| `ID` | Số |
| `Full name` | Họ và tên |
| `Date of birth` | Ngày sinh |
| `Sex` | Giới tính |
| `Nationality` | Quốc tịch |
| `Place of origin` | Quê quán |
| `Place of residence 1` + `Place of residence 2` | Địa chỉ |
| `Date of expiry` | Ngày hết hạn |
| `Face` | Portrait image |
| `QR` | QR code image |

## Tech stack

| Component | Package |
|---|---|
| UI | Windows Forms, .NET 8 |
| Image processing & OCR | [Emgu.CV](https://www.emgu.com) 4.5.4 (Tesseract built in) |
| Object detection | [YoloV8](https://github.com/dme-compunet/YoloSharp) 4.1.5 (ONNX Runtime) |
| OCR language data | `tessdata/vie.traineddata` (included) |

## Getting started

### Requirements

- Windows 10/11
- Visual Studio 2022 with the **.NET desktop development** workload (.NET 8 SDK)
- Two YOLOv8 models exported to ONNX (not included in this repo)

### 1. Clone

```bash
git clone https://github.com/Shuzukochan/VN-ID-Card-Detector-Using-EmguCV-and-YoloV8.git
```

### 2. Add the models

Create a `modelYolo` folder in the project root and put the two ONNX files inside, **with exactly these names**:

```
modelYolo/
├── detectionCCCD.onnx   # detects the whole ID card
└── detectionText.onnx   # detects the fields listed above (class names must match)
```

> `modelYolo/` is git-ignored, so the models stay local.

### 3. Build & run

1. Open `CanCuocCongDanDetect.sln` in Visual Studio.
2. Build (`Ctrl + Shift + B`) — NuGet packages are restored automatically.
3. Run with `F5`.

> The app loads `modelYolo/` and `tessdata/` with the relative path `../../../`, so run it from Visual Studio (working directory `bin/Debug/net8.0-windows`).

## Usage

1. On the start screen, click **Bắt đầu** (Start).
2. Choose the input:
   - **File → Open Picture** to load an image, or
   - **File → Webcam → Open** to start the camera, then **Tools → Screenshot** to capture a frame.
3. **Tools → Crop** — detects and crops the ID card.
4. **Tools → Reconize** — detects every field and fills in the extracted text, portrait and QR code.
5. **File → Webcam → Close** to stop the camera.

## Result

![Result](https://github.com/user-attachments/assets/f2385570-4c51-465e-b8b1-42ace07ad295)

## Project structure

```
CanCuocCongDanDetect.sln / .csproj
Program.cs              # entry point
Home.cs                 # start screen
Detect.cs               # detection, cropping, OCR, webcam logic
Resources/              # logo, cover image
tessdata/vie.traineddata
modelYolo/              # (you add) ONNX models
```

## Limitations

- Only works with the card layout the models were trained on; other layouts need retraining.
- OCR accuracy depends on lighting and image sharpness; a fixed threshold (90) is used for all fields.
- Only the first detected card in the image is processed.

## License

[MIT](LICENSE.md) © 2024 Shuzuko
