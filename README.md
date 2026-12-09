# 🌾 THE TARNISHED
### AI-Powered Crop Disease Detection & Telugu Voice Advisory for Farmers

<p align="center">
  <strong>Turning crop images into actionable agricultural intelligence.</strong>
  <br/>
  An AI-powered agricultural assistant designed to make crop disease diagnosis and practical farming guidance accessible to Telugu-speaking farmers.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AI-Computer%20Vision-16A34A?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Interface-WhatsApp-25D366?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-Telugu-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-Prototype-blue?style=for-the-badge" />
</p>

---

## 🌱 What is THE TARNISHED?

For many farmers, identifying a crop disease early is only half the problem. Understanding what to do next, which treatment to consider, and when to apply it can be equally challenging.

**THE TARNISHED** addresses this problem through an AI-powered agricultural advisory system.

Farmers can send a photograph of an affected crop through WhatsApp or use the web interface. The system analyzes the image, evaluates additional agricultural context, and generates a practical advisory in Telugu, including a voice-based response.

Instead of simply returning a disease label, the system aims to answer a more important question:

**"My crop is affected. What should I do next?"**

## ✨ Key Features

### 1. AI-Powered Disease Detection
- Deep-learning-based crop disease classification.
- Image-based diagnosis using a trained PyTorch model.
- Prediction confidence and classification probabilities.
- Image validation and unsupported-input handling.

### 2. Telugu Voice-Based Agricultural Advisory
- Generates farmer-friendly advisory messages in Telugu.
- Converts generated Telugu text into speech using Google Text-to-Speech.
- Provides actionable guidance through audio instead of relying entirely on written instructions.
- Makes agricultural technology more accessible to users with limited digital literacy.

### 3. Crop Growth Stage Analysis
- Calculates crop growth stages using sowing dates.
- Estimates days since sowing and days until harvest.
- Tracks crop development progress.
- Identifies critical growth stages and stage-specific disease susceptibility.

### 4. Weather-Based Risk Assessment
- Integrates weather information through Open-Meteo.
- Evaluates environmental conditions relevant to disease risk.
- Considers weather context while generating agricultural recommendations.
- Supports location-based weather assessment using Telangana district coordinates.

### 5. WhatsApp Integration
- Accepts crop photographs through WhatsApp.
- Processes incoming messages using Twilio webhooks.
- Extracts farming context such as sowing date and district from messages.
- Returns disease diagnosis and agricultural guidance through the messaging workflow.

### 6. Treatment-Oriented Recommendations
The advisory engine generates structured recommendations containing:
- Identified disease.
- Suggested action.
- Treatment product and dosage, where available.
- Application timing and method.
- Safety precautions.
- Expected results and urgency.

### 7. Web-Based Crop Analysis
- Responsive web interface.
- Upload crop photographs directly.
- Enter sowing date and location information.
- View diagnosis, crop-stage information, weather risk and recommendations.
- Listen to generated Telugu audio.

---

## 🧠 How It Works

THE TARNISHED connects computer vision with agricultural context to generate a more useful response.

```mermaid
flowchart TD
    A["Farmer uploads crop image"] --> B["FastAPI Backend"]
    B --> C["Image Validation"]
    C --> D["Trained Deep Learning Model"]
    D --> E["Disease Classification"]
    E --> F["Crop Stage Analysis"]
    F --> G["Weather Risk Assessment"]
    G --> H["Agricultural Advisory Engine"]
    H --> I["Telugu Text Generation"]
    I --> J["Google Text-to-Speech"]
    J --> K["Farmer Receives Diagnosis and Voice Advisory"]

    L["WhatsApp / Twilio"] --> B
    M["Web Interface"] --> B
```

### The processing pipeline

| Stage | What happens |
|---|---|
| Input | Farmer submits a crop photograph and optional farming information. |
| Validation | The backend validates the uploaded image and request parameters. |
| Prediction | The trained deep-learning model identifies the crop disease. |
| Crop analysis | The system calculates the crop's current growth stage using its sowing date. |
| Weather analysis | Weather information is retrieved and evaluated for environmental risk. |
| Advisory | The advisory engine generates structured treatment recommendations. |
| Voice | Telugu text is converted into an MP3 audio response. |
| Output | Diagnosis, recommendations and voice advisory are returned to the farmer. |

---

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | PyTorch, FastAI |
| Computer Vision | Image-based classification |
| Backend | FastAPI |
| Frontend | HTML5, CSS3, JavaScript |
| Weather Integration | Open-Meteo |
| WhatsApp Integration | Twilio API |
| Text-to-Speech | Google Text-to-Speech (gTTS) |
| Image Processing | Pillow, NumPy |
| API Server | Uvicorn |

---

## 🏗️ Project Structure

```text
the-tarnished/
│
├── audio/
│   └── Generated Telugu advisory audio
│
├── backend/
│   ├── api/
│   │   ├── predict_router.py
│   │   └── webhook_router.py
│   │
│   ├── core/
│   │   └── config.py
│   │
│   ├── models/
│   │   └── maize_classifier.pkl
│   │
│   ├── advisory.py
│   ├── crop_stage.py
│   ├── main.py
│   ├── model.py
│   ├── voice.py
│   ├── weather.py
│   ├── requirements.txt
│   └── .env.example
│
├── frontend/
│   ├── css/
│   │   └── style.css
│   ├── js/
│   │   ├── api.js
│   │   └── app.js
│   ├── index.html
│   └── README.md
│
├── models/
│   └── maize_classifier.pkl
│
├── notebooks/
│   ├── maize_classifier.ipynb
│   ├── export_torchscript.py
│   └── test_torchscript.py
│
├── DEPLOYMENT.md
├── check_dataset.py
└── configure_webhook.py
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10 or later.
- Git.
- pip.
- A Twilio account (only required for WhatsApp integration).

### 1. Clone the repository

```bash
git clone https://github.com/SyedSultan0/the-tarnished.git

cd the-tarnished
```

### 2. Set up the backend

```bash
cd backend

python -m venv .venv
```

Activate the environment:

**Windows**
```powershell
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file inside the `backend/` directory using `.env.example` as a template.

Configure the following:

```env
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token

PUBLIC_BASE_URL=http://localhost:8000

TWILIO_WHATSAPP_NUMBER=your_whatsapp_number

CORS_ALLOW_ORIGINS=http://localhost:8080

DEBUG=True
```

Twilio credentials are required for the WhatsApp integration. The browser-based prediction endpoint does not require Twilio credentials.

**Important:** Never commit your actual `.env` file or API credentials.

### 4. Add the trained model

The backend expects the trained model at:

```text
models/maize_classifier.pkl
```

The model is required for image classification. Ensure the model file is available at the expected project-root location before starting the application.

### 5. Start the backend

From the `backend/` directory:

```bash
python -m uvicorn main:app --host 0.0.0.0 --port 8000
```

The API will be available at:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 6. Start the frontend

Open another terminal:

```bash
cd frontend

python -m http.server 8080
```

Visit:

```text
http://localhost:8080
```

You can now upload a crop image and interact with the advisory system.

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Application status |
| GET | `/health` | Backend health check |
| GET | `/welcome` | Welcome information |
| POST | `/predict` | Crop disease prediction and advisory |
| POST | `/twilio/webhook` | WhatsApp message processing |
| GET | `/audio/{file}` | Retrieve generated audio |
| GET | `/docs` | Interactive API documentation |

### Example prediction request

The `/predict` endpoint accepts multipart form data.

```bash
curl -X POST "http://localhost:8000/predict" \
  -F "image=@crop_leaf.jpg" \
  -F "crop=maize" \
  -F "sowing_date=2026-06-01" \
  -F "district=Warangal"
```

The response includes:

- Disease classification and confidence.
- Crop growth-stage information.
- Weather risk assessment.
- Structured agricultural advisory.
- Telugu advisory text.
- Generated audio URL.

---

## 🌾 Current Model Scope

The current trained image-classification model supports **maize**.

The crop-stage calculation module contains configurations for:
- Maize
- Cotton
- Paddy
- Chilli

However, having crop-stage configurations does not mean the disease-classification model supports those crops. The current prediction pipeline explicitly validates maize-only inference.

The system is structured to allow future expansion as additional crop-specific models and validated advisory knowledge become available.

---

## 🔮 Future Improvements

- Expand disease classification to additional crops.
- Improve model performance across different lighting and field conditions.
- Integrate more regional languages.
- Introduce expert-verified agricultural knowledge and retrieval-based advisory generation.
- Add farmer history and persistent session management.
- Improve recommendations using more detailed environmental and agricultural context.
- Extend deployment for wider real-world accessibility.

---

## 🎯 Project Vision

Agricultural technology should not be limited by language, literacy, or access to complicated applications.

THE TARNISHED explores how computer vision, weather intelligence, and regional-language voice interfaces can work together to make agricultural assistance more accessible.

**The goal is simple: help farmers move from identifying a crop problem to understanding what action they can take next.**

---

## 👨‍💻 Author

**Syed Sultan Mohiuddin Quadri**

Computer Science & Engineering | AI/ML Developer

- GitHub: [@SyedSultan0](https://github.com/SyedSultan0)
- Project: [THE TARNISHED](https://github.com/SyedSultan0/the-tarnished)

---

<p align="center">
  <strong>Built with the idea that technology should reach the people who need it most. 🌱</strong>
</p>
