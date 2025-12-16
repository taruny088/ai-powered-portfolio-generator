# AI-Powered Portfolio Generator

An AI-powered web application that generates complete portfolio website templates (HTML, CSS, and JavaScript) from natural language prompts.

## Features
- Converts user prompts into frontend website code
- Generates structured HTML, CSS, and JavaScript files
- Uses prompt engineering for controlled AI output
- Simple Streamlit-based user interface

## Tech Stack
- Python
- Streamlit
- LangChain
- Google Gemini API
- HTML, CSS, JavaScript

## How It Works
1. User enters a description of the portfolio website
2. The prompt is processed using Google Gemini via LangChain
3. The AI generates frontend code in a structured format
4. HTML, CSS, and JavaScript files are automatically created

## Installation & Run
```bash
pip install -r requirements.txt
streamlit run app.py
