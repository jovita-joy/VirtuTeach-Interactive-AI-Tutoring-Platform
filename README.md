# 🎓 VirtuTeach – Interactive AI Tutoring Platform

VirtuTeach is a premium, voice-powered interactive AI tutoring platform that enables students to learn complex academic topics through immersive voice chat, real-time 3D avatar lip-sync, and Retrieval-Augmented Generation (RAG).

Developed using a modern Python backend (Flask & Flask-SocketIO) and a high-performance WebGL frontend (Three.js), VirtuTeach allows users to learn from two distinct AI personalities who speak in their own cloned neural voices and adapt to your course material (including custom PDF uploads).

---

## ✨ Features

*   **👥 Dual-Tutor Personalities:**
    *   **Luna (Fun & Jolly):** Explains concepts using real-life analogies, creative stories, and a warm, conversational style. Perfect for friendly learning sessions.
    *   **Leo (Logical & Analytical):** Breaks down complex topics into structured, step-by-step reasoning using precise, direct language. Perfect for analytical learning.
*   **🗣️ Cloned Neural Voices:** Integrates Microsoft Edge TTS voices (`en-US-JennyNeural` and `en-US-ChristopherNeural`) to synthesize real-time voice replies with high-quality accents and zero CPU/VRAM overhead.
*   **🎭 3D Avatar Lip-Sync:** Renders responsive 3D GLB/GLTF avatars directly in the browser using **Three.js**. Employs a custom mathematical amplitude envelope to extract visemes in real-time, mapping audio playback perfectly to mouth and bone movements.
*   **📚 RAG-Powered Custom Courseware:**
    *   Powered by **FAISS** (vector index) and **SentenceTransformers** (`all-MiniLM-L6-v2`) to perform semantic retrieval over educational materials.
    *   **Custom PDF Ingestion:** Upload your own textbooks, notes, or slides. The system automatically parses, chunks, embeds, and loads them into the active tutoring session.
*   **🎙️ Integrated Voice Input:** Built-in speech-to-text recognition allowing students to simply click the microphone and voice their doubts instead of typing.
*   **⚡ Chunked Audio Streaming:** Uses **Flask-SocketIO** to stream synthesized speech in small, consecutive blocks, achieving sub-10s initial playback latency instead of waiting for the full response to generate.

---

## 🛠️ Tech Stack

### Frontend (Client-side)
*   **Structure & Markup:** Semantic HTML5
*   **Styling:** Modern Vanilla CSS3 (Custom Glassmorphic Dark UI theme, glowing canvas overlays, floating particles, and fluid layouts)
*   **Graphics & Animation:** **Three.js** (WebGL-based GLTF/GLB loader, skeleton bone rotation, and morph targets)
*   **Real-time Communication:** Socket.IO Client
*   **APIs:** Web Speech API (Web Speech Recognition)

### Backend (Server-side)
*   **Web Framework:** **Flask**
*   **WebSocket Engine:** **Flask-SocketIO** (configured with fallback gevent/threading server)
*   **AI Model Integration:** **Google Gemini API** (handles logical tutor prompts and contextual RAG reasoning)
*   **Semantic Search & RAG:** **FAISS** (Vector Index) & **SentenceTransformers** (Embedding Generation)
*   **Audio Synthesis:** **Edge-TTS** (Python package for asynchronous Edge voice generation)

---

## 📁 Repository Structure

```text
API Trail/
├── app.py                      # Main entrypoint & SocketIO server setup
├── index.html                  # Tutor selection landing page
├── topics.html                 # Course topic & custom PDF upload page
├── learning.html               # Main WebGL 3D classroom and chat screen
├── requirements.txt            # Python dependencies
├── .env                        # Environment variables (API Keys)
├── css/
│   └── style.css               # Unified modern stylesheet & animations
├── js/
│   ├── tutorSelect.js          # Selection & visual card feedback logic
│   ├── topicSelect.js          # Handles topic choice & custom PDF uploads
│   ├── learning.js             # Classroom orchestration
│   ├── avatar.js               # Three.js 3D model loaders
│   ├── three.module.js         # Core WebGL rendering engine
│   └── GLTFLoader.js           # GLB/GLTF model parser
├── intelligence_module/
│   ├── chatbot.py              # Personalities, RAG pipeline, & prompts
│   ├── llm.py                  # Gemini API connection handler
│   ├── ingest.py               # PDF parser, text-splitter, & FAISS builder
│   └── vectorstore/            # Stores local vector index databases (.faiss / .pkl)
├── voice_cloning/
│   ├── tts_engine.py           # Edge-TTS voice cloning connector
│   └── text_utils.py           # TTS text helper functions
└── static/
    └── audio/                  # Location for pre-built & runtime TTS WAV files
```

---

## 🚀 Getting Started

### 📋 Prerequisites
Make sure you have **Python 3.8+** installed on your system.

### 🔌 Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/virtuteach.git
    cd virtuteach
    ```

2.  **Create a virtual environment & activate it:**
    ```bash
    # Windows
    python -m venv venv
    venv\Scripts\activate

    # macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Install the dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set up your environment variables:**
    Create a `.env` file in the root folder and add your Gemini API Key:
    ```env
    GEMINI_API_KEY=your_gemini_api_key_here
    ```

---

## 🎮 Running the Application

Start the Flask-SocketIO server by running:
```bash
python app.py
```

Once running, open your web browser and navigate to:
```text
http://localhost:5000
```

1.  Select your preferred Tutor (**Luna** or **Leo**).
2.  Choose one of the core academic topics, or upload your own **PDF** to start a custom learning experience.
3.  Click **Enter Session** to permit audio autoplay.
4.  Interact via text/voice, or hit **Start Lesson** to listen to the tutor guide you through the material!

---

## 📜 License
This project is licensed under the MIT License.
