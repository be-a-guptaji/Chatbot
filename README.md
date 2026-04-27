# Q&A Chatbot

A small Q&A chatbot application (single-file entrypoint `app.py`).

This repository contains the minimal app and a `requirements.txt` for dependencies.

## Requirements

- Python 3.8+
- pip

## Setup

1. Create and activate a virtual environment:

   On Windows PowerShell:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

2. Install dependencies:

   ```powershell
   python -m pip install -r requirements.txt
   ```

## Run

Run the app with:

```powershell
python app.py
```

(if the project requires additional environment variables, add them to a `.env` file and do not commit it.)

## Project structure

- `app.py` — application entrypoint
- `requirements.txt` — Python dependencies
- `.gitignore` — files to ignore in git

## Contributing

Small fixes and improvements welcome. Open issues or PRs.