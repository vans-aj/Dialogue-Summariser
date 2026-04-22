# Text Summarizer App

A web application that automatically summarizes text using the T5 transformer model from HuggingFace.

## Features

- **Fast Summarization**: Uses the pre-trained T5 model for accurate text summarization
- **Clean UI**: Simple and intuitive web interface for entering content
- **Smart Processing**: Automatically cleans input text (removes HTML tags, extra spaces, etc.)
- **GPU Support**: Leverages MPS (Mac), CUDA (Nvidia), or CPU for processing

## Tech Stack

- **Backend**: FastAPI with Python
- **Frontend**: HTML/CSS/JavaScript
- **ML Model**: T5ForConditionalGeneration (HuggingFace Transformers)
- **Hardware**: Supports Apple Silicon (MPS), NVIDIA GPU, and CPU

## Installation

1. Install dependencies:
```bash
pip install fastapi uvicorn transformers torch pydantic python-multipart
```

2. Ensure you have the T5 model saved locally at `./saved_summary_model/`

## Running the App

Start the server:
```bash
uvicorn app:app --reload
```

Then open your browser to `http://localhost:8000` and start summarizing text!

## How It Works

1. Enter or paste text in the input field
2. Click "Summarize"
3. The backend processes the text with the T5 model
4. Your summary appears instantly

## API

- **POST** `/summarize/` - Summarize text
  - Input: `{"dialogue": "your text here"}`
  - Output: `{"summary": "summarized text"}`

- **GET** `/` - Serves the web interface
