# Changelog

All notable changes to RecoverAI are documented in this file.

## [Unreleased]
### Added
- OSS health files: `LICENSE` (MIT), `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `PRIVACY.md`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, issue/PR templates, and `.gitattributes`.
- `LAUNCH-PACK.md`, `social-preview.png`, and `demo-storyboard.yaml` for open-source launch readiness.

### Fixed
- Replaced local `file:///` links in `README.md` with relative repository paths.
- Replaced hardcoded local image path in `demo_video_teleprompter_script_v3.md` with relative path `outro_architecture_flow_slide_hd.png`.

## [0.1.0] - Initial Buildathon Release (Untagged)
- Loop 1: Payment Failure Recovery pipeline with deterministic classifier, LLM recommender (Ollama `mistral:7b` / Gemini), Policy Engine, Action Executor, and SQLite append-only audit log triggers.
- Loop 2: Checkout Abandonment Recovery pipeline with margin-protecting policy checks.
- Loop 3: Duplicate Charges & Fraud Escalation pipeline with idempotent refund headers.
- Flask dark-mode merchant dashboard (`app.py`, `templates/index.html`) with Demo Mode and instant snapshot reset.
- Razorpay Test Mode REST API integration (`razorpay_client.py`) and Slack webhook escalation alerts.
