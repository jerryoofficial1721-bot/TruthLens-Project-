# TruthLens

TruthLens ek fake news detection project hai. Ye kisi news claim ya text ko check karta hai aur batata hai ke wo sach ke kitna qareeb hai, aur saath mein fact-check sources bhi dikhata hai.

**Developed by:** Namra

## Features

- **Machine Learning classification:** TF-IDF vectorization aur Logistic Regression model (scikit-learn) se text ko classify kiya jata hai.
- **Google Fact Check Tools API:** Existing fact-check articles search karke claim ki verification dikhayi jati hai.
- **GDELT integration:** GDELT news database se related news coverage aur sources dhoondhe jaate hain.
- **Web interface:** Simple web page se claim enter karke result dekha ja sakta hai.
- **Docker support:** Project Docker container mein bhi chal sakta hai.
- **Windows batch scripts:** `start.bat` aur `start_offline.bat` se Windows par easily run kiya ja sakta hai.

## Tech Stack

- Python
- Flask (app.py aur wsgi.py)
- scikit-learn (TF-IDF, Logistic Regression)
- Google Fact Check Tools API
- GDELT API
- SQL (schema.sql)
- Docker

## Project Structure

```
TruthLens-Project/
├── app.py               # Main Flask application
├── wsgi.py              # WSGI entry point for production server
├── requirements.txt     # Python dependencies
├── schema.sql           # Database schema
├── Dockerfile           # Docker image setup
├── .dockerignore        # Files ignored by Docker
├── .env.example         # Example environment variables
├── .gitignore           # Files ignored by Git
├── start.bat            # Windows: start with internet/APIs
├── start_offline.bat    # Windows: start in offline mode
├── INSTALLATION.md      # Setup guide
└── README.md            # Project overview
```

## Quick Start

Poori installation guide ke liye [INSTALLATION.md](INSTALLATION.md) dekhein.

```bash
git clone https://github.com/jerryoofficial1721-bot/TruthLens-Project-.git
cd TruthLens-Project-
pip install -r requirements.txt
cp .env.example .env
python app.py
```

## Environment Variables

`.env.example` ko `.env` naam se copy karke apni values bharein. Real API keys kabhi GitHub par upload na karein.

## Documentation

Detailed technical documentation project ki PDF file mein hai:
`TruthLens_FYP_technical_documentation_with_logo (2).pdf`

---

## Developer

**Namra**
Final Semester Project, 2026
