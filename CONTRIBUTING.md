# Contributing to RecoverAI

Thanks for taking a look at RecoverAI. Contributions that improve policy safety, test coverage, documentation, or bug fixes are welcome.

## Core Architecture Rules
Please read [AGENTS.md](AGENTS.md) and [POLICY.md](POLICY.md) before modifying recovery logic. In short:
1. The LLM only **recommends** one of the 4 actions (`RETRY`, `SEND_RECOVERY_LINK`, `ESCALATE`, `STOP`) with reasoning — it never calls external APIs directly.
2. Failure/abandonment/duplicate classification is deterministic Python code (no AI).
3. The Policy Engine is deterministic code with absolute veto power.
4. Only the Action Executor calls external APIs (Razorpay, Slack).
5. All state transitions and steps write to the append-only `audit_log` (SQLite triggers enforce no `UPDATE` / `DELETE`).
6. Keep `execution_result` separate from `business_outcome`.

## Local Setup & Checks
```bash
git clone https://github.com/abhijitsvsk/Recoverr-ai-pipeline.git
cd Recoverr-ai-pipeline
pip install -r requirements.txt
python app.py
```

Before opening a pull request:
- Do not commit `.env`, API keys, or local `.db` snapshots.
- Run `python -m py_compile app.py classifier.py llm_recommender.py policy_engine.py action_executor.py`.
- Run `python test_interrupted_run.py` to verify crash-resumption behavior on a clean SQLite database.
- Describe what changed, why, and any limits or unverified areas in your PR.
