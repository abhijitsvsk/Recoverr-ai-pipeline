# Launch Pack — RecoverAI (`abhijitsvsk/Recoverr-ai-pipeline`)

> Review and post manually as a human. Never auto-post, fabricate metrics, or ask for stars.
> Snapshot note: Benchmark numbers below are **synthetic 100-record evaluation suites per loop** (from [README.md](README.md)), not live merchant production data.

## 0. Pre-Launch Quick Check
- [x] **BLOCKER — Add OSI License:** `LICENSE` (`MIT`) added.
- [x] **BLOCKER — Add demo visual at top of README:** `restored_dashboard_exact.png` embedded in top fold; `social-preview.png` (`1280×640`) ready for GitHub Social preview. *(Still recommended: replace static screenshot with a 15s GIF/video.)*
- [x] Fixed local links in `README.md` (`file:///` → relative repo paths).
- [x] Fixed personal path leak in `demo_video_teleprompter_script_v3.md:10` (replaced with `outro_architecture_flow_slide_hd.png`).
- [ ] Clean up untracked scratch files/images in working tree before tagging release (`=`, `*.txt` dumps, `title_banner_slide*.png`, `restored_full_index*.html`, `recover_ai_live_test.db-journal`)
- [x] Added `PRIVACY.md` documenting Google Fonts loaded in `templates/index.html` lines 8–10 (and offline opt-out).
- [x] Added `SECURITY.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, issue/PR templates, and `.gitattributes`.
- [ ] Tag first release (`git tag v0.1.0 && git push --tags`) — required for package managers & catalogs
- [ ] Tested clean-machine 1-line install: `git clone https://github.com/abhijitsvsk/Recoverr-ai-pipeline.git && cd Recoverr-ai-pipeline && pip install -r requirements.txt && python app.py`
  - *Note:* `[MEASURE THIS]` — clean-machine setup & dashboard startup time not yet measured here.
- [ ] Upload `social-preview.png` (`1280×640`, `89.9 KB`) in **GitHub Repo → Settings → Social preview**
- [ ] Set up to 20 GitHub topics: `ai-agents`, `payments`, `razorpay`, `python`, `flask`, `sqlite`, `policy-engine`, `ollama`, `fintech`, `payment-recovery`, `audit-log`, `guardrails`, `idempotency`, `webhooks`, `buildathon`

### Anti-Cliché & Tone Checklist
- [x] No `"game-changing"`, `"revolutionary"`, `"supercharge"`, `"seamless"`, `"blazingly fast"`
- [x] No `"please star"`, `"drop a star"`, or star-goal milestones
- [x] Honest limitations and tradeoffs included (synthetic suites, Test Mode checkout boundary, missing license/CI/tags)
- [x] Exact commands & verified repo numbers instead of marketing adjectives
- [ ] Optional: remove `"enterprise-grade"` on `README.md:9` before posting to HN/Reddit

---

## 1. Hacker News (`Show HN`)
- **URL:** `https://github.com/abhijitsvsk/Recoverr-ai-pipeline` (link straight to repo — no waitlist or login wall)
- **Title** *(51 chars — inside 40–60 char target)*:
  `Show HN: RecoverAI – Policy-gated Razorpay recovery`
- **First comment** *(post immediately after submitting; stay online 2–4h to reply)*:
  > Hey HN, I built RecoverAI because most AI payment-recovery demos let the LLM call financial APIs directly—so a bad recommendation can trigger retry loops, unsafe discounts, or blind refunds on uncaptured revenue.
  >
  > How it works: strict separation of powers in Python + SQLite.
  > 1. Classifier: deterministic lookup (`TEMPORARY`, `PERMANENT`, `REPEATED_FAILURE`, `UNKNOWN` in Loop 1; no AI)
  > 2. LLM Recommender: receives structured context (category, attempt count, amount, timing, retry budget) via Ollama (`mistral:7b`) or Gemini and returns one of 4 decisions (`RETRY`, `SEND_RECOVERY_LINK`, `ESCALATE`, `STOP`) plus a short reason
  > 3. Policy Engine: plain deterministic code with veto power—LLM recommendations never bypass it (e.g., on `REPEATED_FAILURE` > ₹10,000, LLM recommended `ESCALATE`, Policy blocked it and forced `STOP`)
  > 4. Action Executor: only layer allowed to call Razorpay Test Mode REST APIs (`/v1/orders`, `/v1/payment_links`, refund endpoints with `X-Refund-Idempotency`) and Slack webhooks
  > 5. Audit & Verification: SQLite triggers (`audit_log_no_update`, `audit_log_no_delete`) enforce append-only logs, `event_id` uniqueness enforces idempotency, and API execution status is tracked separately from actual payment outcome
  >
  > Real numbers (synthetic 100-record benchmark suite per loop, not live merchant traffic):
  > - Loop 1 (payment failures): ₹650,204.00 uncaptured at risk → ₹70,127.00 captured (10.79%)
  > - Loop 2 (checkout abandonment): ₹859,212.00 at risk → ₹55,379.00 recovered (6.45%); Policy blocked ₹34,552.40 in unsafe discount nudges
  > - Loop 3 (duplicate charges): ₹352,883.00 at risk → ₹263,927.00 refunded (74.79%, 58/100)
  >
  > Current limits:
  > - Built for Razorpay Buildathon (Track 03) on synthetic datasets; real merchant conversion rates are `[MEASURE THIS]`.
  > - Live Razorpay calls cover Test Mode order/payment-link creation and refund header auth; end-to-end refund capture requires interactive browser Checkout payment IDs.
  > - Local latency breakdown per live step is `[MEASURE THIS]` on target hardware.
  > - Demo Mode compresses retry backoff timing only—policy logic is unchanged.
  >
  > Try it locally:
  > ```sh
  > git clone https://github.com/abhijitsvsk/Recoverr-ai-pipeline.git
  > cd Recoverr-ai-pipeline
  > pip install -r requirements.txt
  > python app.py
  > ```
  >
  > License: MIT. Curious what edge cases or policy invariants people running real payment ops would test first.

---

## 2. Subreddit Posts (1–2 Exact Pain-Owner Subs)
Matched subreddits from `audit_repo.py` + `data/subreddit_rules.json` (snapshot `2026-12-26`; **verify live sidebar manually before posting**):
- **`r/AI_Agents`** (`[verify-sidebar]` — working demo + honest limitations, disclose authorship)
- **`r/LocalLLaMA`** (`[verify-sidebar]` — only emphasize the local Ollama `mistral:7b` path, hardware specs, and reproducible evals; do not pitch cloud APIs)
- **`r/SideProject`** (`[verify-sidebar]` — friendly Day-1 testbed; short native video/GIF + story + direct link)

> **Safety Warning — `r/opensource` (Oct 24, 2026 rules):** Do NOT post there. It enforces *"no AI"*, repo age **`>=365 days`**, **`>=3` contributors**, poster Reddit account **`>=1 yr`** with significant activity, and English-only.

- **Title (`r/AI_Agents` / `r/SideProject`, problem-first):**
  `I built a policy-gated payment recovery agent where the LLM never calls Razorpay directly`
- **Body:**
  > Most AI agent demos for payments hand API credentials straight to the LLM. One bad output can spam retries, send unauthorized discounts, or issue duplicate refunds.
  >
  > I built RecoverAI (MIT) for the Razorpay Buildathon to test a strict separation of powers: https://github.com/abhijitsvsk/Recoverr-ai-pipeline
  >
  > *(Attach a 15-second native GIF/video of Scenario B (Escalation) right here — native media outperforms bare links.)*
  >
  > What it actually does:
  > - Deterministic classifier assigns the category (no AI guessing)
  > - LLM (`mistral:7b` via Ollama or Gemini) recommends one of 4 actions (`RETRY`, `SEND_RECOVERY_LINK`, `ESCALATE`, `STOP`) + reasoning from structured context
  > - Deterministic Policy Engine approves or blocks every action — e.g. on `REPEATED_FAILURE` > ₹10,000, the LLM chose `ESCALATE` and Policy blocked it to `STOP`
  > - Action Executor is the only component calling Razorpay Test Mode APIs or Slack webhooks
  > - SQLite triggers (`audit_log_no_update`, `audit_log_no_delete`) block updates/deletes on the audit log
  > - Tracks API execution result separately from actual payment outcome
  >
  > Synthetic benchmark snapshot (100 records per loop, not live merchant data):
  > - Loop 1 (payment failures): ₹650,204 at risk → ₹70,127 captured (10.79%)
  > - Loop 2 (checkout abandonment): ₹859,212 at risk → ₹55,379 recovered (6.45%), ₹34,552.40 in discount nudges blocked
  > - Loop 3 (duplicate charges): ₹352,883 at risk → ₹263,927 refunded (74.79%)
  >
  > Run locally: `git clone https://github.com/abhijitsvsk/Recoverr-ai-pipeline.git && cd Recoverr-ai-pipeline && pip install -r requirements.txt && python app.py`
  >
  > Current limitations: synthetic evaluation data, Razorpay Test Mode scope (interactive Checkout payment IDs out of scope for headless refund tests), and no packaged CLI/Docker image yet. Also `[MEASURE THIS]` for local hardware specs / VRAM / latency if posting to `r/LocalLLaMA`.

---

## 3. Niche YouTube Creator Outreach (5–10 Channels)
> Target channels covering AI agent guardrails, fintech/payments engineering, or Python/Ollama builds. Send a **15-sec clip/GIF + 1 concrete override example** — never a bare link.

**Subject / DM:** `15s demo: Policy engine overriding an LLM payment action`

> Hey {{CREATOR_NAME}}, enjoyed your recent video on {{THEIR_NICHE}}.
>
> I built an open-source Razorpay Buildathon project (RecoverAI) testing a rule-gated pattern for AI agents touching money: the LLM recommends an action, a deterministic Policy Engine approves or blocks it, and SQLite triggers lock the audit log append-only.
>
> Here's a 15-second clip showing the Policy Engine overriding an LLM `ESCALATE` recommendation to `STOP` above ₹10,000: {{GIF_OR_CLIP_LINK}}
>
> Repo: https://github.com/abhijitsvsk/Recoverr-ai-pipeline — no pressure, just thought the separation-of-powers demo might fit a roundup or guardrails segment.

---

## 4. Global / Chinese OSS Wave

### A. `ruanyf/weekly` (`https://github.com/ruanyf/weekly/issues`)
> **Note:** Live `ruanyf/weekly` issue tag check returned **HTTP 403 (unauthenticated GitHub rate limit)**. Check the most recent open issues manually and confirm whether `【开源自荐】` or `【工具自荐】` is currently active before submitting.

- **Title:** `【开源自荐】RecoverAI：策略引擎管控的 Razorpay AI 支付挽回流水线`
- **Body:**
  > - 项目地址：https://github.com/abhijitsvsk/Recoverr-ai-pipeline
  > - 简介：面向支付失败挽回、弃单挽回与重复扣款处理的 AI Agent 原型，采用「LLM 仅做建议 + 确定性策略引擎硬拦截 + 独立执行器 + SQLite 触发器不可变审计日志」的分权架构。
  > - 亮点：
  >   - 覆盖 3 条独立流程（各 100 条合成基准数据），所有资金相关 API 调用均经过策略校验
  >   - 执行结果（HTTP 200）与业务结果（实际入账）分离记录，事件级 `event_id` 幂等
  >   - 内置 Flask 深色看板与一键重置演示模式
  > - 局限：基于合成测试集与 Razorpay Test Mode，尚未接入生产级自动退款闭环。
  > - 运行：`git clone https://github.com/abhijitsvsk/Recoverr-ai-pipeline.git && cd Recoverr-ai-pipeline && pip install -r requirements.txt && python app.py`

### B. HelloGitHub (`https://hellogithub.com`)
- 1-sentence plain description + 15s demo GIF + `https://github.com/abhijitsvsk/Recoverr-ai-pipeline` + MIT.

### C. V2EX (`Show V2EX` node) / Linux.do
- Lead with the AI-agent financial safety problem, the concrete `REPEATED_FAILURE` > ₹10,000 LLM override example, the 15s GIF, honest synthetic-benchmark caveat, and 1-line run command.

---

## 5. Awesome Lists & Directories (from `find_targets.py`)
> Note: Live `awesome-*` eligibility check shows **0 stars** (HTML fallback; age/releases unavailable due to unauthenticated API 403). Typical `awesome-*` lists ask for **100+ stars and age ≥30d** — verify each repo's `CONTRIBUTING.md` before opening a PR.

**High-relevance smaller lists (good early check after adding `LICENSE` + GIF):**
- `karthikrshet/awesome-indian-payments` (1★, pushed 2026-12-23) — https://github.com/karthikrshet/awesome-indian-payments
- `ishandutta2007/Awesome-Dunning-Failed-Payment-Recovery` (0★, pushed 2026-11-15) — https://github.com/ishandutta2007/Awesome-Dunning-Failed-Payment-Recovery
- `ishandutta2007/Awesome-Smart-Retry-Payment-Recovery` (0★, pushed 2026-11-10) — https://github.com/ishandutta2007/Awesome-Smart-Retry-Payment-Recovery

**Major AI agent lists (target later once repo has `LICENSE`, GIF, CI, tag, and traction):**
- `e2b-dev/awesome-ai-agents` (31,493★, pushed 2026-12-05) — https://github.com/e2b-dev/awesome-ai-agents
- `Shubhamsaboo/awesome-llm-apps` (149,467★, pushed 2026-12-26) — https://github.com/Shubhamsaboo/awesome-llm-apps
- `Arindam200/awesome-ai-apps` (17,338★, pushed 2026-12-22) — https://github.com/Arindam200/awesome-ai-apps
- `dipakkr/awesome-ai-engineering` (22,773★, pushed 2026-10-21) — https://github.com/dipakkr/awesome-ai-engineering

**Curated Directories:**
- OpenAlternative (`https://openalternative.co`), AlternativeTo (`https://alternativeto.net`), DevHunt (`https://devhunt.org`), daily.dev (`https://daily.dev`), HelloGitHub (`https://hellogithub.com`), V2EX (`https://www.v2ex.com/go/create`), Linux.do (`https://linux.do`).

---

## 6. Product Hunt Note
Skip Product Hunt on launch week — run `Show HN` and developer/AI communities first. Consider PH 1–2 weeks later only if non-developers can click through a hosted zero-login demo.
