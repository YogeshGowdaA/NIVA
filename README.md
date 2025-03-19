# NIVA – Natural Interactive Voice Assistant

NIVA (Natural Interactive Voice Assistant) is a voice-based AI assistant designed to make information and assistance more accessible to people across different linguistic backgrounds, particularly in rural Indian communities.

The application allows users to interact with an AI assistant through speech rather than typing. It converts spoken input into text, generates a contextual response using Google's Gemini model, and converts the response into audio.

## Features

- **Voice-based interaction:** Speak directly to NIVA using your device's microphone.
- **Speech recognition:** Converts recorded speech into text using Google's Speech Recognition service.
- **AI-powered responses:** Uses Gemini 2.0 Flash to generate conversational responses.
- **Text-to-speech:** Converts AI-generated responses into audio using gTTS.
- **Audio processing:** Uses pydub to adjust generated speech playback speed.
- **Accessible interface:** Simple browser-based interface requiring no manual text input.
- **Empathetic communication:** Uses a custom system prompt to encourage clear, approachable, and empathetic responses.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Speech-to-Text | SpeechRecognition, Google Speech Recognition |
| Language Model | Gemini 2.0 Flash |
| Text-to-Speech | gTTS |
| Audio Processing | pydub, FFmpeg |
| API Communication | REST APIs |
| Environment Management | python-dotenv |

## Architecture

```text
             User
              |
              v
       Browser Interface
        (HTML/CSS/JS)
              |
              v
       Record Voice Input
       (MediaRecorder API)
              |
              v
       FastAPI Backend
              |
              v
        Speech-to-Text
       (Google Recognition)
              |
              v
        Recognized Text
              |
              v
        Gemini 2.0 Flash
         (AI Response)
              |
              v
        Text-to-Speech
             (gTTS)
              |
              v
       Audio Processing
            (pydub)
              |
              v
       Generated MP3 Audio
              |
              v
       Browser Audio Player
```

## Project Structure

```text
NIVA/
│
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
└── static/
    ├── index.html
    ├── styles_v2.css
    └── .gitkeep
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/NIVA.git
cd NIVA
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install FFmpeg

pydub requires FFmpeg to process WebM and MP3 audio.

**macOS**
```bash
brew install ffmpeg
```

**Ubuntu / Debian**
```bash
sudo apt update
sudo apt install ffmpeg
```

**Windows**

Install FFmpeg and add its `bin` directory to your system PATH.

### 5. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINIAPI_KEY=your_gemini_api_key
```

Obtain a Gemini API key through [Google AI Studio](https://aistudio.google.com/).

Never commit your actual `.env` file or API key to GitHub.

### 6. Run the Application

Start the FastAPI server:

```bash
python main.py
```

The backend runs at:

```text
http://127.0.0.1:3000
```

Open the application in your browser:

```text
http://127.0.0.1:3000
```

Allow microphone access when prompted and click **Ask NIVA** to begin interacting.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the frontend |
| POST | `/speech_to_text/` | Converts uploaded audio into text |
| POST | `/generate-response/` | Generates an AI response using Gemini |
| POST | `/text-to-speech/` | Converts generated text into an MP3 audio response |

### Interaction Workflow

1. The user records audio through the browser.
2. JavaScript sends the recorded WebM audio to the speech recognition endpoint.
3. The backend converts the audio into WAV format using pydub.
4. SpeechRecognition extracts the recognized text.
5. The recognized text is sent to Gemini to generate a response.
6. The response is converted into speech using gTTS.
7. The processed MP3 file is returned to the browser and played through the audio element.

## Configuration and Requirements

- Python 3.9 or later (use a version compatible with the installed dependencies).
- A valid Gemini API key.
- FFmpeg installed and accessible through PATH.
- A working internet connection for Google Speech Recognition, Gemini API, and gTTS.
- A browser that supports the MediaRecorder API and microphone access.

## Future Improvements

- Support language-aware text-to-speech instead of fixed English speech generation.
- Improve multilingual speech recognition and response generation.
- Add conversation history and contextual follow-up interactions.
- Introduce emergency assistance workflows and relevant local information.
- Improve error handling and audio-file cleanup.
- Add authentication, rate limiting, and production-ready deployment configuration.

## License

This project is available under the MIT License. See [LICENSE](LICENSE) for details.

---

**NIVA – Making voice-based AI assistance more accessible, one conversation at a time.**# NIVA – Natural Interactive Voice Assistant

NIVA (Natural Interactive Voice Assistant) is a voice-based AI assistant designed to make information and assistance more accessible to people across different linguistic backgrounds, particularly in rural Indian communities.

The application allows users to interact with an AI assistant through speech rather than typing. It converts spoken input into text, generates a contextual response using Google's Gemini model, and converts the response into audio.

## Features

- **Voice-based interaction:** Speak directly to NIVA using your device's microphone.
- **Speech recognition:** Converts recorded speech into text using Google's Speech Recognition service.
- **AI-powered responses:** Uses Gemini 2.0 Flash to generate conversational responses.
- **Text-to-speech:** Converts AI-generated responses into audio using gTTS.
- **Audio processing:** Uses pydub to adjust generated speech playback speed.
- **Accessible interface:** Simple browser-based interface requiring no manual text input.
- **Empathetic communication:** Uses a custom system prompt to encourage clear, approachable, and empathetic responses.

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, FastAPI |
| Speech-to-Text | SpeechRecognition, Google Speech Recognition |
| Language Model | Gemini 2.0 Flash |
| Text-to-Speech | gTTS |
| Audio Processing | pydub, FFmpeg |
| API Communication | REST APIs |
| Environment Management | python-dotenv |

## Architecture

```text
             User
              |
              v
       Browser Interface
        (HTML/CSS/JS)
              |
              v
       Record Voice Input
       (MediaRecorder API)
              |
              v
       FastAPI Backend
              |
              v
        Speech-to-Text
       (Google Recognition)
              |
              v
        Recognized Text
              |
              v
        Gemini 2.0 Flash
         (AI Response)
              |
              v
        Text-to-Speech
             (gTTS)
              |
              v
       Audio Processing
            (pydub)
              |
              v
       Generated MP3 Audio
              |
              v
       Browser Audio Player
```

## Project Structure

```text
NIVA/
│
├── main.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
└── static/
    ├── index.html
    ├── styles_v2.css
    └── .gitkeep
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/NIVA.git
cd NIVA
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Install FFmpeg

pydub requires FFmpeg to process WebM and MP3 audio.

**macOS**
```bash
brew install ffmpeg
```

**Ubuntu / Debian**
```bash
sudo apt update
sudo apt install ffmpeg
```

**Windows**

Install FFmpeg and add its `bin` directory to your system PATH.

### 5. Configure Environment Variables

Create a `.env` file in the project root:

```env
GEMINIAPI_KEY=your_gemini_api_key
```

Obtain a Gemini API key through [Google AI Studio](https://aistudio.google.com/).

Never commit your actual `.env` file or API key to GitHub.

### 6. Run the Application

Start the FastAPI server:

```bash
python main.py
```

The backend runs at:

```text
http://127.0.0.1:3000
```

Open the application in your browser:

```text
http://127.0.0.1:3000
```

Allow microphone access when prompted and click **Ask NIVA** to begin interacting.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Serves the frontend |
| POST | `/speech_to_text/` | Converts uploaded audio into text |
| POST | `/generate-response/` | Generates an AI response using Gemini |
| POST | `/text-to-speech/` | Converts generated text into an MP3 audio response |

### Interaction Workflow

1. The user records audio through the browser.
2. JavaScript sends the recorded WebM audio to the speech recognition endpoint.
3. The backend converts the audio into WAV format using pydub.
4. SpeechRecognition extracts the recognized text.
5. The recognized text is sent to Gemini to generate a response.
6. The response is converted into speech using gTTS.
7. The processed MP3 file is returned to the browser and played through the audio element.

## Configuration and Requirements

- Python 3.9 or later (use a version compatible with the installed dependencies).
- A valid Gemini API key.
- FFmpeg installed and accessible through PATH.
- A working internet connection for Google Speech Recognition, Gemini API, and gTTS.
- A browser that supports the MediaRecorder API and microphone access.

## Future Improvements

- Support language-aware text-to-speech instead of fixed English speech generation.
- Improve multilingual speech recognition and response generation.
- Add conversation history and contextual follow-up interactions.
- Introduce emergency assistance workflows and relevant local information.
- Improve error handling and audio-file cleanup.
- Add authentication, rate limiting, and production-ready deployment configuration.

## License

This project is available under the MIT License. See [LICENSE](LICENSE) for details.

---

**NIVA – Making voice-based AI assistance more accessible, one conversation at a time.**