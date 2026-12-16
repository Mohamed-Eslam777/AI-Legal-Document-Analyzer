# Legal Document Analyzer

A web app that explains a legal document in simple Arabic, or compares two documents. It uses the Google Gemini API.

## Features
- One document: lists 3 key obligations and 2 high-risk clauses
- Two documents: lists 3 main differences and one clause missing from the first
- Guesses the document type while you type
- Print or save the results from the browser

## Tech stack
- Python, Flask
- Google Gen AI SDK (`gemini-2.5-flash`)
- HTML, CSS, JavaScript

## How to run
You need Python 3 and a Gemini API key.

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```
Create a `.env` file:
```
GEMINI_API_KEY=your_key
```
Start the app:
```bash
python app.py
```
Open http://127.0.0.1:5000. This starts Flask in debug mode, so use it for local work only.

The text you paste is sent to Google for analysis. The results are not legal advice.
