# Website url of WordWave-studio
https://wordwave.streamlit.app/

# 🎙️ WordWave Studio – AI Audiobook & Voice Generator

**WordWave Studio** is a feature-rich, web-based AI text-to-speech and audiobook production application built with Python, Streamlit, and Microsoft Edge TTS.

Transform written content into natural-sounding audio, generate multi-character conversations, and produce complete audiobooks with optional background music and synchronized word-by-word subtitles.

Designed for content creators, audiobook producers, educators, and developers who need a simple yet powerful audio production workflow.

## ✨ Key Features

### 🎙️ 1. Quick Voice Generator
- Convert text into natural-sounding speech.
- Support for multiple languages and regional accents.
- Automatic language detection.
- Male and female voice selection.
- Adjustable speech speed and pitch.
- Upload and extract text from PDF, DOCX, and TXT files.
- Live text statistics: characters, words, sentences, and estimated reading time.
- Audio preview and MP3 download.

### 🎭 2. Multi-Voice Dialogue Generator
- Create conversations using multiple AI voices.
- Assign different languages and voices to individual characters.
- Add or remove characters dynamically.
- Speaker-based dialogue recognition.
- Automatic audio merging.
- Natural pauses between dialogue lines.
- Export complete conversations as MP3.

**Example Script:**
```text
[Alex]: Hello! Welcome to our podcast.
[Sarah]: Thank you! It's great to be here.
[Alex]: Let's get started.
```

### 📚 3. Professional Audiobook Studio
- Generate complete audiobooks from long-form text.
- Full-text synthesis using a single Edge TTS streaming session.
- Upload optional background music.
- Adjust background music volume.
- Automatic background music looping and mixing.
- Optional PDF line-break cleanup.
- MP3 export at 192 kbps.
- Audio duration and generation-time information.

### 📝 4. Word-by-Word Subtitle Generation
- Collect word-boundary timing metadata during speech synthesis.
- Generate synchronized word-by-word SRT subtitles.
- Preserve individual word timestamps.
- Download subtitles separately for video editing and content production.

### ⚡ 5. Generation & Progress Monitoring
- Sequential integer progress display from 0% to 100%.
- Live generation status messages.
- Separate progress tracking for text extraction and audio generation.
- Audio processing and export status.
- Error reporting when generation fails.

## 🛠️ Technology Stack

- **Python** – Core application logic
- **Streamlit** – Interactive web interface
- **Microsoft Edge TTS** – Text-to-speech engine
- **AsyncIO** – Asynchronous audio streaming
- **PDFPlumber** – PDF text extraction
- **Python-Docx** – Word document processing
- **Pydub** – Audio merging, mixing, and processing
- **LangDetect** – Automatic language detection
- **Regex** – Text processing and word extraction

## 🎯 Use Cases

- AI audiobook creation
- YouTube voice-over production
- Educational audio content
- Podcast dialogue generation
- Multilingual narration
- Video subtitle creation
- Text-to-speech applications

## 🚀 Project Goal

WordWave Studio aims to make audiobook and voice-over production accessible through a single lightweight application, combining voice generation, dialogue creation, audio processing, and subtitle production in one workflow.

**Turn your words into audio with WordWave Studio!** 🎧
