# ♻️ Smart Waste Sorter

An AI-powered waste classification system that uses a **Raspberry Pi**, camera, and **Liquid AI's LFM2.5-VL-450M** vision-language model to determine whether an item belongs in **Trash** or **Recycling**.

This project demonstrates how edge AI can be deployed on low-power hardware to support smarter waste management and recycling efforts.

---

## 📷 Project Demo

### Input
The Raspberry Pi camera captures an image of an item.

### Processing
The image is sent to a local AI model running through **llama.cpp**.

### Output
The model analyzes the image and classifies it as:

- 🗑️ Trash
- ♻️ Recycling

---

## 🚀 Features

- Real-time image capture using a Raspberry Pi camera
- AI-powered waste classification
- Runs locally without relying on cloud services
- Lightweight deployment using a quantized vision-language model
- Flask-based web interface for user interaction
- Fast local inference using llama.cpp

---

## 🛠️ Tech Stack

### Hardware
- Raspberry Pi
- Camera Module / USB Camera

### AI Model
- Liquid AI **LFM2.5-VL-450M**
- Quantized Format: **Q4_K_M GGUF**

### Inference Engine
- llama.cpp
- Local API interface

### Backend
- Python
- Flask

### Frontend
- HTML
- CSS
- JavaScript

---

## 🏗️ System Architecture

```text
┌──────────────┐
│ Raspberry Pi │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Camera     │
└──────┬───────┘
       │ Captures Image
       ▼
┌──────────────┐
│ Flask Server │
└──────┬───────┘
       │ Sends Request
       ▼
┌──────────────┐
│  llama.cpp   │
│  Local API   │
└──────┬───────┘
       │
       ▼
┌─────────────────────┐
│ LFM2.5-VL-450M VLM  │
└──────┬──────────────┘
       │
       ▼
┌──────────────┐
│ Classification│
│ Trash / Recy. │
└──────────────┘
```

---

## ⚙️ How It Works

1. User places an item in front of the camera.
2. Raspberry Pi captures an image.
3. Flask backend receives the image.
4. Image is sent to the local llama.cpp API.
5. The Liquid AI vision-language model analyzes the image.
6. Model determines whether the item is:
   - Trash
   - Recycling
7. Classification result is displayed in the web interface.

---

## 📁 Project Structure

```text
smart-waste-sorter/
│
├── app.py
├── requirements.txt
│
├── static/
│   ├── css/
│   ├── js/
│   └── images/
│
├── templates/
│   └── index.html
│
├── camera/
│   └── capture.py
│
├── screenshots/
│
└── README.md
```

---

## 🔧 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/smart-waste-sorter.git

cd smart-waste-sorter
```

### Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux/macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Application

Start the Flask server:

```bash
python app.py
```

Open your browser and navigate to:

```text
http://localhost:5000
```

---

## 🧠 AI Model Information

| Component | Technology |
|------------|------------|
| Vision-Language Model | Liquid AI LFM2.5-VL-450M |
| Model Format | GGUF |
| Quantization | Q4_K_M |
| Runtime | llama.cpp |
| Deployment Target | Raspberry Pi |

---

## 👨‍💻 My Contributions

For this
