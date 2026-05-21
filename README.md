<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=0,2,4&height=180&section=header&text=🔢%20Handwritten%20Digit%20Recognition&fontSize=36&fontColor=fff&animation=fadeIn&fontAlignY=50&desc=Deep%20Learning%20%7C%20CNN%20%7C%20MNIST%20%7C%2099.55%25%20Accuracy&descAlignY=70&descSize=16"/>

<br/>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.9+-FFD43B?style=flat-square&logo=python&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

![Accuracy](https://img.shields.io/badge/Accuracy-99.55%25-brightgreen?style=flat-square)
![Dataset](https://img.shields.io/badge/Dataset-MNIST%2070k-blue?style=flat-square)
![Inference](https://img.shields.io/badge/Inference-Under%2050ms-orange?style=flat-square)

</div>

---

## What Is This?

A convolutional neural network trained on the MNIST dataset that recognizes handwritten digits in real time. Draw a digit or upload an image — the model predicts it instantly with full confidence scores for all 10 digit classes.

---

## Screenshots

| Home Page | Drawing Canvas | Upload Mode |
|:---:|:---:|:---:|
| ![Home](assets/screenshots/HomePage.png) | ![Canvas](assets/screenshots/Canvas.png) | ![Studio](assets/screenshots/Studio.png) |

| Predict 2 | Predict 8 | Predict 0 |
|:---:|:---:|:---:|
| ![2](assets/screenshots/Canvas.png) | ![8](assets/screenshots/Canvas2.png) | ![0](assets/screenshots/Canvas3.png) |

---

## Features

- Draw digits on a freehand canvas with adjustable brush size
- Upload image files — PNG, JPG, BMP supported
- Real-time predictions in under 50ms
- Full confidence breakdown for all 10 digit classes (0–9)
- Clean two-page UI — landing page and prediction workspace
- Pre-trained model included — no training required to run

---

## How It Works

```
  Draw on canvas  ──OR──  Upload an image
              ↓
  Grayscale → Threshold → Crop → Pad → Resize 28×28 → Normalize
              ↓
  Conv Block 1 → Conv Block 2 → Dense(256) → Softmax(10)
              ↓
  Predicted Digit  ·  Confidence %  ·  Class Probabilities
```

### Preprocessing Steps

| Step | Operation | Why |
|---|---|---|
| 1 | Grayscale conversion | Remove color, keep structure |
| 2 | Otsu thresholding | Clean binary black and white image |
| 3 | Bounding box crop | Remove empty space around digit |
| 4 | Padding | Center digit with breathing room |
| 5 | Resize to 28×28 | Match MNIST training format |
| 6 | Normalize 0–255 → 0.0–1.0 | Scale pixels for neural network |

---

## Model Architecture

```
Input (28 × 28 × 1)
        │
        ▼
┌──────────────────────────────────┐
│  Conv2D(32, 3×3) ReLU            │
│  Conv2D(32, 3×3) ReLU            │  ← detects edges and strokes
│  MaxPooling2D                    │
│  Dropout(0.25)                   │
└──────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│  Conv2D(64, 3×3) ReLU            │
│  Conv2D(64, 3×3) ReLU            │  ← learns curves and shapes
│  MaxPooling2D                    │
│  Dropout(0.25)                   │
└──────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│  Flatten                         │
│  Dense(256) ReLU                 │  ← combines learned features
│  Dropout(0.5)                    │
│  Dense(10) Softmax               │  ← final class probabilities
└──────────────────────────────────┘
        │
        ▼
   Prediction (0–9)
```

| Hyperparameter | Value |
|---|---|
| Optimizer | Adam (lr = 1e-3) |
| Loss | Sparse Categorical Crossentropy |
| Augmentation | Rotation ±10°, Zoom ±10%, Shifts ±10% |
| Batch Size | 128 |
| Callbacks | ReduceLROnPlateau + EarlyStopping |
| Test Accuracy | **99.55%** |

---

## Project Structure

```
handwritten-digit-recognition/
│
├── app.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── README.md                       # This file
│
├── model/
│   └── mnist_cnn_v2_model.keras    # Pre-trained CNN model
│
├── notebooks/
│   └── train_on_colab.ipynb        # Google Colab training notebook
│
└── assets/
    ├── screenshots/
    │   ├── HomePage.png
    │   ├── Studio.png
    │   ├── Canvas.png
    │   ├── Canvas2.png
    │   └── Canvas3.png
    └── samples/
        └── 0-9 sample digit images
```

---

## Getting Started

### 1. Clone the repo
```bash
git clone https://github.com/sufyans594/handwritten-digit-recognition.git
cd handwritten-digit-recognition
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the app
```bash
streamlit run app.py
```

Open `http://localhost:8501` in your browser.

> The pre-trained model is included. No training required.

---

## Retrain the Model (Optional)

**Google Colab — Recommended (Free GPU)**
1. Open `notebooks/train_on_colab.ipynb` in Google Colab
2. Set runtime to T4 GPU
3. Run all cells — takes around 5 minutes
4. Download `mnist_cnn_v2_model.keras` and replace in `model/`

**Local Machine**
```bash
python -c "from app import *; get_model()"
```

---

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Streamlit + Custom CSS |
| Drawing Input | streamlit-drawable-canvas |
| ML Framework | TensorFlow 2.x / Keras |
| Image Processing | OpenCV + Pillow |
| Dataset | MNIST (70,000 samples) |
| Training | Google Colab T4 GPU |

---

## License

Open source under the MIT License.

---

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=0,2,4&height=80&section=footer"/>

**Sufyan Sajid**

[![GitHub](https://img.shields.io/badge/GitHub-sufyans594-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/sufyans594)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/sufyan-sajid-304a70307)

</div>
