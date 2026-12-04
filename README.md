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

Although this was a team project, my primary role focused on the development and optimization of the AI classification system.

### AI Model Development
- Developed the original waste classification workflow used before deployment.
- Helped design the logic and prompting strategy used to classify items as **Trash** or **Recycling**.
- Contributed to the integration of the vision-language model into the overall system architecture.

### Testing & Optimization
- Conducted extensive testing using a variety of recyclable and non-recyclable items.
- Tweaked and refined the backend code to improve classification accuracy.
- Evaluated model responses under different conditions, including lighting, camera angles, and object placement.
- Identified and corrected sources of inconsistent classifications.
- Assisted in improving the reliability and consistency of model predictions.

### Validation & Quality Assurance
- Tested the complete workflow from image capture to final classification.
- Verified communication between the Flask backend and the llama.cpp API.
- Documented model behavior and recommended improvements based on testing results.
