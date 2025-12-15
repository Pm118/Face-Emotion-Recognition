# Face Emotion Recognition Project

## Description
This project uses computer vision and deep learning to detect human emotions from facial expressions in real time. A trained CNN-based deep learning model is used to classify emotions such as Happy, Sad, Angry, Surprise, and Neutral using live webcam input.

## Features
- Real-time face detection using OpenCV
- Emotion prediction using a trained deep learning model (`emotion_model.h5`)
- Live webcam-based emotion recognition
- Clean and modular code structure for easy understanding

## Tech Stack
- Python
- TensorFlow / Keras
- OpenCV
- NumPy
- Scikit-learn

## Project Files
- `emotion_predict.py` – Detects face and predicts emotion
- `face_detect.py` – Handles face detection logic
- `emotion_model.h5` – Trained deep learning model
- `.gitignore` – Ignores unnecessary files like virtual environment
- `README.md` – Project documentation

## How to Run

1. Clone the repository:
```bash
git clone https://github.com/Pm118/Face-Emotion-Recognition.git
2. Go to the project directory:
```bash
cd Face-Emotion-Recognition
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python emotion_predict.py

## Demo / Output
<img width="1868" height="934" alt="Screenshot 2025-12-14 185147" src="https://github.com/user-attachments/assets/e66dea2c-7235-42b4-b804-d18e18340869" />
<img width="1697" height="824" alt="Screenshot 2025-12-14 185302" src="https://github.com/user-attachments/assets/56bd8a7c-10b4-42c0-bc99-14c55c33f75e" />




