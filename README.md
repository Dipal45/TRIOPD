# TRIOPD – Multimodal Parkinson’s Disease Detection

### Voice • Handwriting • Gait Analysis

TRIOPD is an academic machine learning project that explores Parkinson’s Disease (PD) screening through three non-invasive digital biomarkers: handwriting, voice and gait.

The project aims to develop independent machine learning pipelines for analysing patterns associated with Parkinson’s Disease and investigate how predictions from different modalities can be combined within a multimodal framework.

**Note:** TRIOPD is an academic research project, not a clinically validated diagnostic system.

---

## 1. Project Overview

Parkinson’s Disease is a progressive neurological disorder that can affect movement, speech, coordination and motor control.

TRIOPD explores machine learning techniques to analyse measurable characteristics from:

- **Handwriting:** Spiral and meander drawing patterns.
- **Voice:** Acoustic and spectral characteristics of speech.
- **Gait:** Walking patterns and stride-related measurements.

Each modality has its own preprocessing, feature extraction and classification workflow. The project also explores multimodal prediction fusion.

## 2. Key Features

- Multimodal Parkinson’s Disease screening research.
- Handwriting-based pattern analysis.
- Voice-based acoustic feature analysis.
- Gait-based statistical and temporal feature analysis.
- Machine learning classification.
- Exploration of late-fusion approaches.
- Model evaluation using accuracy, precision, recall, F1-score and ROC-AUC.
- Web application structure with separate frontend and backend components.

## 3. System Architecture

```text
             INPUT DATA
                  |
       +----------+----------+
       |          |          |
   Handwriting   Voice      Gait
       |          |          |
  Preprocessing Preprocessing Preprocessing
       |          |          |
  Feature       Feature     Feature
  Extraction    Extraction  Extraction
       |          |          |
  ML Model      ML Model    ML Model
       |          |          |
  Prediction    Prediction  Prediction
       |          |          |
       +----------+----------+
                  |
          Prediction Fusion
                  |
           Final Assessment
                  |
           Results & Reports
```

The three modalities are developed as independent analysis pipelines. Their integration and fusion require compatible participant data, calibrated predictions and further validation.

## 4. Methodology

### 4.1 Handwriting Analysis

- Uses spiral and meander drawing patterns.
- Explores numerical features extracted from handwriting samples.
- Uses machine learning classification to investigate motor-related variations.

### 4.2 Voice Analysis

- Analyses speech recordings.
- Explores acoustic and spectral features, including:
  - Mel-Frequency Cepstral Coefficients (MFCC)
  - Chroma
  - Spectral Contrast
  - Zero-Crossing Rate
  - RMS Energy
  - Spectral Centroid
  - Spectral Bandwidth

### 4.3 Gait Analysis

- Uses the PhysioNet Gait in Parkinson’s Disease dataset in the project's research workflow.
- Focuses on ground reaction force (GRF) and vertical ground reaction force (VGRF) measurements and gait-related characteristics.
- Investigates temporal, statistical and variability-based gait features.
- The gait classification task focuses on distinguishing Parkinson’s Disease samples from control samples.

**Important:** The research dataset workflow and the existing web application's gait implementation are not yet fully integrated. The web application's current gait code should not be interpreted as a completed implementation of the full PhysioNet pipeline.

### 4.4 Multimodal Fusion

The project explores combining predictions from handwriting, voice and gait models.

Late fusion approaches, including weighted prediction fusion and fuzzy logic, are part of the project development.

The current fusion implementation requires further integration and validation before its output can be treated as a reliable multimodal assessment.

## 5. Technologies Used

| Category           | Technologies              |
| ------------------ | ------------------------- |
| Programming        | Python, JavaScript        |
| Frontend           | React                     |
| Backend            | FastAPI                   |
| Machine Learning   | Scikit-learn              |
| Data Processing    | NumPy, Pandas, SciPy      |
| Model Utilities    | Joblib                    |
| Computer Vision    | OpenCV, MediaPipe         |
| Audio Processing   | Librosa                   |
| Data Visualization | Matplotlib, Seaborn       |
| Development        | Jupyter Notebook, VS Code |

The exact dependencies are listed in the backend `requirements.txt` and frontend `package.json` files.

## 6. Experimental Results

The following results were reported in the project's academic documentation.

| Modality          | Reported Accuracy | Other Reported Metrics                 |
| ----------------- | ----------------: | -------------------------------------- |
| Handwriting       |               82% | F1-score: 0.80                         |
| Voice             |            99.12% | Sensitivity: 100%, Specificity: 98.26% |
| Gait              |            78.26% | Sensitivity: 92.31%, Specificity: 60%  |
| Multimodal Fusion |   Not established | AUC: 0.477                             |

**Interpretation:**

- Handwriting and voice experiments demonstrated classification potential.
- The reported gait model achieved higher sensitivity than specificity.
- The fusion AUC indicates that the current fusion experiment needs improvement.

These are experimental, dataset-specific results from the project documentation. They are not guaranteed application performance or evidence of clinical diagnostic accuracy.

## 7. Datasets

The project research uses the following datasets:

1. **Spiral HandPD Dataset:** Handwriting and drawing patterns.
2. **Parkinson’s Disease Speech Dataset:** Voice and speech characteristics.
3. **PhysioNet Gait in Parkinson’s Disease Dataset:** Ground reaction force and gait measurements.

The modalities are processed independently. The datasets do not necessarily contain participant-aligned samples across all three modalities.

Dataset access and usage must follow the respective dataset providers' terms.

## 8. Repository Structure

```text
TRIOPD/
│
├── README.md
├── .gitignore
├── backend/
│   ├── app/
│   ├── ml/
│   ├── data/
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── tests/
├── text/
└── start_servers.bat
```

The repository is organised into frontend, backend, machine learning and testing components.

## 9. Installation and Setup

### Prerequisites

- Python 3.10 or a compatible version for the installed dependencies.
- Node.js and npm.
- Git.

### Step 1: Clone the repository

```bash
git clone https://github.com/Dipal45/TRIOPD.git
cd TRIOPD
```

### Step 2: Set up the backend

```bash
cd backend
python -m venv .venv
```

Activate the environment:

**Windows:**

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Step 3: Set up the frontend

Open a separate terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend and backend configuration may require additional environment variables or adjustments depending on the local setup.

## 10. Current Limitations

- The three modalities use independently collected datasets.
- Participant-level alignment across modalities is limited.
- The current fusion experiment has not established improved predictive performance.
- Some application endpoints still contain placeholder or simulated responses.
- The existing web gait implementation requires integration with the complete PhysioNet GRF/VGRF workflow.
- Further subject-independent validation and overfitting analysis are required.
- The system has not undergone clinical validation.

## 11. Future Scope

- Integrate the complete PhysioNet-based gait classification pipeline.
- Improve model generalisation and reduce overfitting.
- Improve participant-level validation.
- Strengthen multimodal fusion and probability calibration.
- Expand datasets and improve participant alignment.
- Improve application testing and reporting.
- Explore longitudinal monitoring of digital biomarkers.
- Conduct clinical validation in collaboration with healthcare professionals.

## 12. Project Team

**Project Title:** Multimodal Parkinson’s Disease Detection Using Voice, Handwriting and Gait Analysis – TRIOPD Framework

**Developed by:**

- Anjali Yadav
- Fatima Zaki
- Dipal Patil
- Harishchandra Gandhare

**Project Guide:** Dr. Achamma Thomas

**Department:** Artificial Intelligence
**Institute:** G. H. Raisoni College of Engineering, Nagpur
**Academic Year:** 2026

## 13. Disclaimer

TRIOPD is an academic research project developed to explore machine learning approaches for Parkinson’s Disease screening.

It is not a clinically validated diagnostic tool and must not be used as a replacement for professional medical examination, diagnosis or treatment.