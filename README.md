# ask — Terminal AI Assistant

`ask` is a lightweight Bash command-line tool that queries the Gemini Interactions API (`gemini-3.5-flash-lite`) directly from your terminal and renders Markdown responses with syntax highlighting using `bat`.

---

## Prerequisites

Make sure the following tools are installed on your system:

* **`bash`** (4.0+)
* **`curl`** — for sending HTTP requests
* **`jq`** — for constructing and parsing JSON
* **`bat`** *(optional)* — for syntax-highlighted Markdown output in the terminal

---

## 1. Get a Gemini API Key

You need a free Gemini API key from Google AI Studio to authenticate your requests (no credit card required for the free tier):

1. Go to [Google AI Studio](https://google.com) and sign in with your Google account.
2. Click **Create API key** and copy the generated key.
3. Add the key to your shell configuration file (`~/.bashrc`, `~/.zshrc`, etc.) so it persists across terminal sessions:

   ```bash
   export GEMINI_API_KEY="your_api_key_here"

