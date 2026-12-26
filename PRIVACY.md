# Privacy Policy

## Data Collection & Third-Party Services
RecoverAI runs locally against SQLite databases and does **not** include built-in analytics or telemetry SDKs.

Detected external/third-party services in this repository:
- **Google Fonts** (`templates/index.html` lines 8–10 loads the `Inter` font from `fonts.googleapis.com` / `fonts.gstatic.com` when the dashboard opens in a browser). Your browser sends standard HTTP request metadata (IP address, User-Agent) to Google when fetching the font.
  - **Offline / opt-out:** Remove the two `<link>` tags for `fonts.googleapis.com` in `templates/index.html` to run the dashboard completely offline using system fonts.
- **Configured API integrations (opt-in only):** When you explicitly supply credentials in `.env`, the Action Executor and Recommender make outbound requests to **Razorpay Test Mode API**, **Slack Webhooks**, and/or **Gemini API** (or local **Ollama**). No credentials or payloads are sent anywhere by this project's authors.

## Contact
Questions or privacy concerns can be raised via [GitHub Issues](https://github.com/abhijitsvsk/Recoverr-ai-pipeline/issues).
