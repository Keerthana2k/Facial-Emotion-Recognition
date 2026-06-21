# 😊 Facial Emotion Recognition using MATLAB

**Institution:** Malnad College of Engineering, Hassan
**Guided By:** Mr. Tejonidhi M.R, Associate Professor


## Team
- Aishwarya M G (4MC18CS003)
- Keerthana Muruli (4MC18CS063)


## Overview
A MATLAB-based Facial Emotion Recognition system using 
transfer learning with pre-trained AlexNet CNN architecture. 
Detects 7 human emotions from static images and live webcam.


## 🎯 Emotions Detected
- 😊 Happy
- 😢 Sad
- 😠 Angry
- 😨 Fear
- 🤢 Disgust
- 😲 Surprise
- 😐 Neutral


## Results
| Metric | Value |
|--------|-------|
| CK+ Dataset Accuracy | 96.6% |
| FER Dataset Accuracy | 70.52% |
| Training Epochs | 20 |
| Training Duration | 5-6 Hours |
| Image Size | 227 x 227 |


## Tools & Technologies
- **MATLAB R2021a**
- **AlexNet** – Pre-trained CNN for transfer learning
- **Deep Learning Toolbox**
- **Image Acquisition Toolbox**
- **Win Video** – Live webcam access
- **Dataset** – FER2013 (Kaggle)


## How It Works
1. FER2013 dataset collected from Kaggle
2. Images resized from 48x48 to 227x227 (AlexNet requirement)
3. Dataset trained using AlexNet for 20 epochs
4. Trained model saved as **myNet**
5. Model used for image processing and live webcam detection
6. Face detected using CascadeObjectDetector
7. Emotion displayed in text box on screen

---

## Features
- Browse image and predict emotion
- Live webcam emotion detection
- Rectangle box highlights detected face
- Text box displays predicted emotion

