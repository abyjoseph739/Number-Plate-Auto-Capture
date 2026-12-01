# Number Plate Auto Capture

A Google Colab notebook for detecting vehicle license plates from images and a live webcam, automatically capturing a plate when the detection is stable, and extracting plate text using OCR.

## Project Overview

This project combines **YOLO-based license plate detection** and **EasyOCR** to locate license plates in an image or live webcam feed, crop the detected plate, and attempt to read the registration characters.

The notebook includes image-based experiments, plate cropping and image preprocessing, OCR experiments, and a final webcam workflow for automatic capture and recognition.

## Features

- License plate detection using a YOLO model.
- Upload and process a still image.
- Draw and inspect detection bounding boxes.
- Crop detected plate regions.
- Image preprocessing (grayscale conversion, resizing, blur, thresholding and contrast enhancement).
- Character recognition using EasyOCR.
- Experimental OCR comparisons and a Tesseract OCR test.
- Browser-based webcam capture in Google Colab.
- Automatic capture after the same plate is detected in a stable position across consecutive frames.
- Save both the annotated full frame and cropped plate image.
- Basic format checking for common Indian vehicle registration formats.

## Technologies

- Python
- Google Colab
- OpenCV
- Ultralytics / YOLO
- EasyOCR
- NumPy
- Matplotlib
- Tesseract OCR (optional experiment)

## Model

The notebook downloads a YOLO license-plate detection model (`license_plate_best.pt`) from Hugging Face:

- Model repository: https://huggingface.co/Koushim/yolov8-license-plate-detection

The downloaded model is loaded through Ultralytics YOLO.

## How It Works

### 1. Setup

The notebook installs the required Python packages and imports the libraries used for computer vision, detection, visualization and OCR.

### 2. Load the Detection Model and OCR Engine

- Downloads and loads `license_plate_best.pt`.
- Initializes EasyOCR for English text recognition.

### 3. Image-Based Detection

Upload an image through the Colab file-upload interface. The notebook runs YOLO on the image, displays the detected plate bounding boxes, and extracts a plate region for further processing.

### 4. Plate Preprocessing and OCR

The detected plate image can be prepared using methods such as:

- Grayscale conversion
- Upscaling
- Gaussian blur
- Otsu thresholding
- CLAHE contrast enhancement

EasyOCR is then used to recognize alphanumeric characters. The notebook contains several experiments comparing OCR input variations.

### 5. Live Webcam Detection and Automatic Capture

The final webcam workflow uses a browser webcam stream inside Google Colab. It continuously reads frames and runs YOLO detection.

The final workflow uses settings including:

- Detection confidence threshold: `0.40`
- Required stable detections: `3`
- Frame delay: `0.20` seconds
- Maximum scan attempts: `120`
- Bounding-box similarity (IoU) threshold: `0.50`

When the best plate detection remains sufficiently consistent across the required consecutive frames, the system captures the frame and plate crop.

### 6. OCR and Validation

The captured crop is:

1. Converted to grayscale.
2. Upscaled.
3. Enhanced with CLAHE.
4. Processed using EasyOCR with an alphanumeric character allowlist.

OCR fragments are combined and cleaned. The notebook also performs a flexible check against common Indian registration-number patterns. **This is only a format check and does not verify a registration number against official vehicle records.**

### 7. Saved Output

The final webcam workflow saves files in:

```text
number_plate_captures/
```

It creates:

- An annotated full-frame image.
- A cropped plate image.

Filenames include a timestamp.

## Requirements

The notebook is intended to be run in **Google Colab**.

It installs most dependencies itself. For the final live-camera workflow, the notebook uses Colab-specific functionality, including browser JavaScript webcam access.

Recommended:

- Google Colab runtime
- GPU runtime for faster model inference (optional but recommended)
- Browser permission to use the webcam
- Adequate lighting and a clearly visible plate

## Running the Notebook

1. Open the notebook in Google Colab.
2. Select **Runtime → Change runtime type** and choose GPU if available.
3. Run the setup and model-loading cells near the beginning.
4. For still-image processing, upload an image when prompted and run the detection/OCR cells.
5. For the final live webcam workflow, run the final camera initialization cell (the notebook's final workflow labels it **Cell 33**).
6. Allow webcam access when the browser asks.
7. Run the automatic capture and OCR cell (labelled **Cell 39** in the notebook).
8. Keep the webcam visible and the notebook running while detection takes place.
9. Check the printed OCR result and the saved images in `number_plate_captures/`.
10. Run the camera-stop cell when finished.

> The notebook contains exploratory and duplicate cells from development. For the final live-camera workflow, use the final webcam section (the camera initialization, frame helper, optional tests, validation helpers, and automatic capture/OCR cells). Some earlier cells are experiments and are not necessary for the final webcam flow.

## Configuration

The final automatic capture cell includes settings that can be adjusted:

| Setting | Default | Purpose |
|---|---:|---|
| `CONFIDENCE_THRESHOLD` | `0.40` | Minimum YOLO confidence for considering a plate detection |
| `REQUIRED_DETECTIONS` | `3` | Consecutive detections required for automatic capture |
| `MAX_ATTEMPTS` | `120` | Maximum number of frames checked |
| `FRAME_DELAY` | `0.20` | Delay between scan iterations (seconds) |
| `MIN_BOX_SIMILARITY` | `0.50` | Minimum IoU to consider the plate position stable |

Adjusting these values may affect capture reliability and speed.

## Limitations

- OCR accuracy depends on image quality, lighting, camera angle, motion blur, plate design and resolution.
- The detector may miss plates or detect false positives.
- OCR output may contain incorrect or missing characters.
- The registration format check is flexible and limited to common patterns; it is not official verification.
- The final webcam implementation is designed for Google Colab and may not work unchanged in a local Jupyter environment.
- The notebook includes experimental/duplicate sections; not every cell is part of the final workflow.
- The model and OCR system should not be treated as a reliable identification or enforcement system without additional testing.

## Output Example (Conceptual)

The final workflow reports:

- Recognized plate text (or an OCR-failure message)
- YOLO detection confidence
- OCR confidence
- Registration-format check result
- Saved full-frame and cropped images

## Project Structure

The project currently consists primarily of a Jupyter notebook:

```text
Number_Plate_Auto_Capture.ipynb
number_plate_captures/       # created by the notebook at runtime
    plate_capture_<timestamp>_full.jpg
    plate_capture_<timestamp>_crop.jpg
license_plate_best.pt         # downloaded by the notebook
```

## Privacy and Responsible Use

Only use this system with images, vehicles and camera footage that you are authorized to process. Captured images may contain personal or identifying information. Handle, store and share the output responsibly and in accordance with applicable privacy and legal requirements.

## License

No project license is specified in the notebook. Add a license file if you intend to distribute or reuse this project publicly.
