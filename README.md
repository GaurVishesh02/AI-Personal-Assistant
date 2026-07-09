# AI Personal Assistant

A simple Flask-based web app that acts as a personal assistant. It can answer any question you ask and summarize emails, powered by AI models served through the Groq API (OpenAI-compatible).

## Features

- **Ask Anything** — Ask any question and get a plain-text, AI-generated answer.
- **Summarize Email** — Paste an email and get a concise 2–3 sentence summary.
- Clean, responsive frontend with async requests (no page reloads).

## Tech Stack

- **Backend:** Python, Flask
- **AI Provider:** Groq API (OpenAI-compatible client)
- **Models used:**
  - `qwen/qwen3-32b` — for the "Ask Anything" feature
  - `openai/gpt-oss-20b` — for the "Summarize Email" feature
- **Frontend:** HTML, CSS, vanilla JavaScript (Fetch API)

## Project Structure

```
AIASSISTANT/
├── main.py                # Flask app with routes and Groq API calls
├── templates/
│   └── index.html         # Frontend UI
├── static/
│   └── style.css           # Styling
├── .env                    # API key (not committed)
├── requirements.txt         # Python dependencies
└── README.md
```

## Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd AIASSISTANT
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
venv\Scripts\activate      # Windows
source venv/bin/activate   # macOS/Linux
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add your Groq API key

Create a `.env` file in the project root and add:

```
GROQ_API_KEY=your_groq_api_key_here
```

You can get a free API key from [console.groq.com](https://console.groq.com).

### 5. Run the app

```bash
python main.py
```

Then open your browser at:

```
http://127.0.0.1:5000
```

## How It Works

1. The Flask backend loads the Groq API key from `.env` using `python-dotenv`.
2. An OpenAI-compatible client is initialized with Groq's base URL:
   ```python
   client = OpenAI(
       api_key=api_key,
       base_url="https://api.groq.com/openai/v1",
   )
   ```
3. The `/ask` and `/summarize` routes accept POST requests, send the user's input to the respective model via `client.chat.completions.create()`, and return the AI's plain-text response as JSON.
4. The frontend uses `fetch()` to send form data and dynamically display the response without reloading the page.

## Notes

- This app uses Groq's free tier, which hosts open-weight models like Qwen, Llama, and GPT-OSS — **not** OpenAI's proprietary models like GPT-4 or GPT-5.
- Responses are instructed (via system prompt) to avoid Markdown formatting for cleaner display in the UI.

## Future Improvements

- Add conversation history / chat memory
- Support file upload for summarizing emails directly from `.txt` or `.eml` files
- Add loading skeletons and better error handling on the frontend
- Deploy to a production server (e.g., Render, Railway) with a proper WSGI server like Gunicorn

## License

This project is open source and available under the [MIT License](LICENSE).
