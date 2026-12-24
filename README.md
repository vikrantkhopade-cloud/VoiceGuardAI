# VoiceGuard AI
### AI-Powered Voice Fraud & Synthetic Speech Detection System

**Your Voice. Our Security.**

VoiceGuard AI is an AI-powered web application designed to identify whether an audio recording contains a genuine human voice or an AI-generated synthetic voice.

The system uses a Convolutional Neural Network (CNN) trained on Log-Mel Spectrogram features to classify audio as **REAL** or **FAKE**.

It provides a simple web dashboard where users can upload audio recordings or record their voice using a microphone and receive an analysis result.

---

## 1. Project Overview

VoiceGuard AI aims to help users screen suspicious voice recordings and identify potentially AI-generated speech.

The application combines:
- Machine Learning
- Deep Learning
- Audio Signal Processing
- Web Development
- Voice Fraud Screening

It is designed as a preliminary screening tool, not as definitive forensic proof of audio authenticity.

## 2. Key Features

- **AI Voice Detection:** Classifies audio as REAL or FAKE.
- **Audio Upload:** Supports common audio formats.
- **Microphone Recording:** Allows users to record audio through their browser.
- **CNN-Based Analysis:** Uses a trained PyTorch CNN model.
- **Audio Processing:** Converts audio into Log-Mel Spectrogram features.
- **Result Dashboard:** Displays prediction, confidence and REAL/FAKE scores.
- **Segment Timeline:** Displays analysis information for audio segments.
- **Animated AI Assistant:** Provides visual feedback during application operations.
- **Input Validation:** Rejects unsuitable audio such as corrupt or insufficient speech recordings.

## 3. Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Machine Learning | PyTorch |
| Deep Learning | Convolutional Neural Network |
| Audio Processing | Librosa, SoundFile |
| Data Processing | NumPy, SciPy |
| Model Evaluation | Scikit-learn |
| Audio Conversion | FFmpeg |
| Browser Interface | HTML5, JavaScript |

## 4. System Architecture

The application follows this workflow:

1. User uploads an audio file or records audio.
2. The Flask backend receives the audio.
3. Audio preprocessing converts it into the required format.
4. Speech segments are extracted and converted into Log-Mel Spectrogram features.
5. The trained CNN model analyses the features.
6. The model generates REAL and FAKE probabilities.
7. The backend returns the analysis result.
8. The frontend displays the result and analysis timeline.

## 5. How VoiceGuard AI Works

**Step 1: Audio Input**

The user uploads an audio file or records a voice through the microphone.

**Step 2: Audio Preprocessing**

The audio is processed at 16 kHz mono sampling rate.

**Step 3: Feature Extraction**

The system generates Log-Mel Spectrogram features with a shape of 64 × 400 for each analysis window.

**Step 4: CNN Prediction**

The trained CNN model analyses the extracted audio features.

**Step 5: Result Generation**

The system produces REAL and FAKE probabilities and displays the predicted category.

## 6. Installation and Setup

### Requirements

- Windows 10 or later
- Python 3.11, 3.12 or 3.13
- Internet connection for initial package installation
- Google Chrome or Microsoft Edge

### Step 1: Download the Project

Download or clone the VoiceGuard AI project repository.

### Step 2: Extract the Project

Extract the project into a folder on your computer.

### Step 3: Start the Application on Windows

Open the project folder and double-click:

`start_windows.bat`

The script creates a Python virtual environment and installs the required packages on the first run.

### Step 4: Open the Website

After the Flask server starts, open:

`http://127.0.0.1:5000`

Keep the terminal window open while using the application.

## 7. API Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/` | GET | Serves the web application |
| `/health` | GET | Checks backend and model health |
| `/api/analyze` | POST | Analyses an uploaded audio file |

## 8. Dataset and Model

The project uses a balanced audio dataset containing:

- Total audio samples: 1,866
- REAL samples: 933
- FAKE samples: 933

### Model Details

- Model: Convolutional Neural Network (CNN)
- Framework: PyTorch
- Input: Log-Mel Spectrogram
- Feature dimensions: 64 × 400
- Output classes: REAL and FAKE
- Model parameters: 286,050

The trained model is stored at:

`models/voiceguard_cnn.pth`

## 9. Testing and Evaluation

The project documentation reports the following model evaluation results:

- Test accuracy: 97.33%
- ROC-AUC: 0.9958
- Automated checks: 326

The automated checks cover application functionality, API, model loading, audio processing, validation, security and browser interface behaviour.

**Important:** Some audio samples in the test dataset are duplicates of training samples. Therefore, the reported accuracy should not be interpreted as guaranteed real-world detection accuracy. Performance on unseen recordings and real-world phone calls requires separate evaluation.

Windows installation and physical microphone testing should be verified on the target computer.

## 10. Limitations

- The model may not correctly classify every unseen voice recording.
- Background noise and recording quality can affect predictions.
- Dataset performance does not guarantee real-world performance.
- The application is a screening tool, not a replacement for professional forensic verification.
- Browser microphone access requires localhost or a secure HTTPS connection.

## 11. Future Scope

- Improve detection using larger and more diverse datasets.
- Add additional synthetic voice detection models.
- Improve performance on noisy recordings.
- Introduce detailed audio visualisation.
- Deploy the application securely using HTTPS.
- Expand testing across browsers and devices.

## 12. Project Structure

```text
VoiceGuardAI/
│
├── archive/
├── data/
├── docs/
├── models/
├── reports/
├── tests/
│
├── frontend.html
├── python.py
├── cnn_model.py
├── audio_utils.py
├── inference.py
├── predict.py
├── evaluate.py
├── train.py
├── requirements.txt
├── start_windows.bat
├── start.sh
└── README.md
```

## 13. Author

**Vikrant Khopade**

MCA Student | AI & Machine Learning Enthusiast | Python Developer

## 14. Conclusion

VoiceGuard AI demonstrates how Deep Learning and Audio Signal Processing can be combined to screen human and AI-generated speech.

The project provides an integrated web application with audio upload, microphone recording, CNN-based analysis and an interactive result dashboard.

---

**VoiceGuard AI — Your Voice. Our Security.**
