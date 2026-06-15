[README.md](https://github.com/user-attachments/files/28941036/README.md)
# WordGame
Voice Recognition Word Game
# Voice-Controlled Educational Word Game

An interactive word game for kids that runs entirely by voice — no keyboard or screen tapping needed. The player speaks a letter, then takes turns naming words that start with that letter while the bot responds with its own words.

---

## Demo

> "Say a word that starts with the letter you want to pick — like apple for A, or dog for D."

The game listens, responds out loud, and keeps score of used words — all through speech.

---

## Features

- 🎙️ **Voice input** — uses your microphone, no typing required
- 🔊 **Text-to-speech feedback** — the bot speaks every response out loud
- 🧠 **Fuzzy word matching** — catches slight mispronunciations and mishearings
- 🔤 **Phonetic letter detection** — say "apple" to pick A, "dog" to pick D
- 🔁 **Auto-retry** — if the mic misses something, it asks again automatically
- 🧹 **Filler word filtering** — ignores "um", "uh", "like" before processing

---

## Technologies Used

| Library | Purpose |
|---|---|
| `speech_recognition` | Captures and transcribes voice input via Google Speech API |
| `pyttsx3` | Text-to-speech engine for bot responses |
| `PyAudio` | Microphone audio input |
| `difflib` | Fuzzy matching for mispronounced or misheard words (built-in) |
| `random` | Bot word selection |

---

## How to Run

**1. Install dependencies**
```bash
pip install speechrecognition pyttsx3 pyaudio
```

> Note: PyAudio on Windows may require a wheel file. If `pip install pyaudio` fails, try:
> ```bash
> pip install pipwin
> pipwin install pyaudio
> ```

**2. Run the game**
```bash
python word_game.py
```

**3. Play**
- Say a word to pick a letter (e.g. "banana" → picks B)
- Take turns naming words that start with that letter
- Say "quit" to end the game

---

## Project Structure

```
word_game.py       # Main game script
README.md          # This file
```

---

## Planned Enhancements

- [ ] Arduino Uno integration for LED visual indicators and physical buttons
- [ ] AI-generated word responses using a large language model
- [ ] Expanded word categories and difficulty levels
- [ ] Adaptive difficulty based on player performance
- [ ] Scoring system with spoken score updates
- [ ] LCD display and physical enclosure for standalone operation

---

## Background

Built as part of an Engineering Technology program project exploring human-computer interaction through voice interfaces. Designed with young learners in mind — the goal was to make the experience feel natural and encouraging without requiring any reading or typing.

---

## Author

**Elisha M. Hayes**  
Engineering Technology Student — Embry-Riddle Aeronautical University  
USAF Veteran | Aircraft Technician  
[linkedin.com/in/e-hayes](https://www.linkedin.com/in/e-hayes)
