
# AI Based Emotion Detection Model

An AI-powered facial emotion detection system built using Convolutional Neural Networks (CNN) and PyTorch. The model detects human emotions from facial expressions using image or webcam input.

## Features

- Real-time emotion detection
- Facial expression recognition using CNN
- Trained on FER2013 dataset
- Webcam and image upload support
- User-friendly Gradio interface
- Deep learning based prediction system

## Emotion Classes

The model can detect the following emotions:

- Angry
- Disgust
- Fear
- Happy
- Sad
- Surprise
- Neutral

## Tech Stack

- Python
- PyTorch
- OpenCV
- Gradio
- NumPy
- Google Colab

## Dataset

Dataset used: **FER2013**

- Image Size: 48x48
- Grayscale facial images
- 7 emotion categories

## Model Architecture

The CNN architecture includes:

- Convolutional Layers
- Batch Normalization
- ReLU Activation
- MaxPooling Layers
- Fully Connected Layer
- Dropout Layer
- Softmax Output Layer

## Project Workflow

1. Data Preprocessing
2. Data Augmentation
3. CNN Model Training
4. Model Evaluation
5. Real-Time Emotion Detection

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/ai-emotion-detection.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python app.py
```

## Future Improvements

- Multi-face emotion detection
- Mobile application deployment
- Better real-time performance
- Advanced architectures like ResNet and EfficientNet

## Authors

- Sharmin Iffat
