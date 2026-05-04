# Auto_reply_chatbot
A Python-powered voice-controlled chatbot that listens to commands, speaks responses, and launches apps/websites. Perfect for hands-free computer control.

## Features

- Text-based conversation with pattern matching
- Voice input using Google Speech Recognition
- Text-to-speech output
- Launch Windows applications
- Open websites in Chrome
- Voice mode for continuous voice commands

## Requirements

- Python 3.8+
- Microphone for voice input
- Speakers/headphones for voice output

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
   ```

2. Create virtual environment:
   ```bash
   python -m venv .venv
   ```

3. Activate virtual environment:
   - Windows: `.venv\Scripts\activate`
   - Linux/Mac: `source .venv/bin/activate`

4. Install dependencies:
   ```bash
   pip install SpeechRecognition pyttsx3 pyaudio pocketsphinx
   ```

5. Download and setup FLAC (for Google speech recognition):
   - Download FLAC from https://ftp.osuosl.org/pub/xiph/releases/flac/flac-1.3.4-win.zip
   - Extract and copy `flac.exe` (64-bit) to `.venv\Scripts\`

## Usage

Run the chatbot:
```bash
python first.py
```

### Commands

- Type messages for text conversation
- Type `audio` to toggle voice mode on/off
- Say `open app notepad` to launch Notepad
- Say `open website google` to open Google
- Say `exit` or `quit` to stop

### Voice Mode

- Type `audio` to enable continuous voice listening
- Speak commands naturally
- Type/say `audio` again to disable voice mode

## Dependencies

- `speech_recognition` - For voice input
- `pyttsx3` - For text-to-speech
- `pyaudio` - Audio library
- `pocketsphinx` - Offline speech recognition fallback
- FLAC executable - Required for Google Speech API

## License

MIT License

