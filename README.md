# MoodMate

A Flask-based web app that explores facial-expression classification and personalized entertainment suggestions. This is a learning project combining computer vision, backend development and persistent data.

## Features
- Upload a photo or capture an image using a webcam.
- Classify facial expressions with DeepFace.
- Show a matching message and an embedded Spotify track.
- Store prediction labels and timestamps in SQLite and display history and summary counts.

## Technology
Python · Flask · DeepFace · Pillow · SQLite · HTML/CSS

## Run locally

```bash
git clone https://github.com/Shreyank5478/Moodmate.git
cd Moodmate
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000. DeepFace may download model weights on first use.

## Project structure
- `app.py` — routes, image handling, inference, recommendations and SQLite history
- `templates/` — web pages
- `static/` — frontend assets
- `data/` — quote data

## Limitations
This is an experimental project, not a reliable measure of a person's actual feelings or a mental-health tool. The current implementation falls back to neutral when inference fails, and uploaded images are stored locally. Use only your own or consented images. Run locally rather than exposing the development server publicly.

## License
See [LICENSE](LICENSE).
