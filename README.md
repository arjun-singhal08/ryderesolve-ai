<div align="center">

# ⚖️ RydeResolve AI
### Multi-Agent Ride-Hailing Dispute Resolution & Verification Dashboard

**Structured adversarial AI review with Rider Advocate, Driver Advocate, and Judge agents—plus automatic human escalation when confidence is low.**

<p>
  <a href="https://ryderesolve-ui.onrender.com">
    <img src="https://img.shields.io/badge/%F0%9F%9A%80_Live_Demo-0D1117?style=for-the-badge&labelColor=1F6FEB&color=58A6FF" alt="Live Demo" />
  </a>
</p>

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Groq_LLM-F55036?style=for-the-badge&logo=lightning&logoColor=white" alt="Groq LLM" />
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=0D1117" alt="Render" />
</p>

> 🌐 **Live Demo:** **[https://ryderesolve-ui.onrender.com](https://ryderesolve-ui.onrender.com)**  
> *(Hosted on Render Free — if idle, the first request takes 30–60s while the backend wakes up.)*

</div>

---

## 💡 How It Works in Simple Terms

> Built for the **Tencent Hackathon**, **RydeResolve** takes messy ride-hailing disputes (**route deviations, cancellation fees, cleaning fees, and lost items**) and runs **3 specialized AI agents in order** instead of relying on a single unverified prompt:
>
> 1. **🙋 Rider Advocate** — reads the trip evidence and argues the strongest fair case for the passenger.
> 2. **🚗 Driver Advocate** — reads the same evidence and argues the strongest fair case for the driver.
> 3. **⚖️ Judge Agent** — weighs both arguments directly against raw GPS telemetry and chat logs, outputs a structured recommendation + confidence score, and **automatically escalates low-confidence cases (< 60%) to a human reviewer**.

---

## 🗺️ Multi-Agent Pipeline & Architecture

```mermaid
flowchart LR
    UI["🖥️ React + Tailwind Dashboard"] -->|"POST /reviews & Poll"| API["⚡ FastAPI Backend<br/>Concurrency Guard & Schema Validator"]
    API --> A1["1️⃣ Rider Advocate<br/>Groq LLM"]
    A1 --> A2["2️⃣ Driver Advocate<br/>Groq LLM"]
    A2 --> A3["3️⃣ Judge Agent<br/>Evidence Weighing + Confidence"]
    A3 -->|"Confidence >= 60%"| REC["✅ Structured Recommendation"]
    A3 -->|"Confidence < 60%"| ESC["🚨 Escalate to Human Review"]
```

---

## 📂 Supported Synthetic Dispute Scenarios

| Category | Dispute Scenario |
| :--- | :--- |
| **🗺️ Route Deviation** | Rider claims the driver took an unnecessarily long route, inflating fare and trip duration. |
| **⏱️ No-Show Cancellation Fee** | Rider disputes a cancellation fee charged after the driver waited at pickup. |
| **🧼 Cleaning Fee Dispute** | Rider contests a post-trip cleaning charge supported by a driver photo description. |
| **📱 Lost Item** | Rider reports a missing phone while post-trip GPS telemetry shows an unscheduled stop. |

> *All case evidence, profiles, timestamps, and policy thresholds are synthetic for demonstration. The app outputs advisory recommendations and never executes real refunds.*

---

## 🛡️ Guardrails & Validation

- **Strict Evidence Grounding:** Every agent must cite exact evidence field paths and is prohibited from inventing policies or using historical star ratings as bias.
- **Strict Judge Schema Validation:** The FastAPI backend validates every response (`decision` in `{UPHELD, REJECTED, PARTIAL, PARTIAL REFUND, ESCALATE, ESCALATE FOR HUMAN REVIEW}`, finite `0–100` confidence, non-empty explanation) before anything reaches the UI.
- **Safe Concurrency & Latency Transparency:** Prevents duplicate reviews on the same case, caps active reviews cleanly, and displays per-agent timing metadata.
- **Server-Side Secret Hygiene:** `GROQ_API_KEY` stays strictly on the backend and is never exposed to frontend bundles or API error payloads.

---

## ⚡ Quickstart (Local Development)

```bash
# 1. Clone repo
git clone https://github.com/arjun-singhal08/ryderesolve-ai.git
cd ryderesolve-ai

# 2. Install backend & frontend dependencies
pip install -r requirements.txt
cd frontend && npm install && cd ..

# 3. Configure environment variable
cp .env.example .env
# Add GROQ_API_KEY=your_groq_api_key_here inside .env
```

Run in two terminals:

```bash
# Terminal 1 — FastAPI Backend (port 8000)
uvicorn api:app --reload --port 8000

# Terminal 2 — React + Vite Frontend (port 5173)
cd frontend && npm run dev
```

*(Original Streamlit prototype can also be run via `streamlit run app.py`.)*

### Tests & Verification
```bash
# Backend unit tests (mocked agents — no live API calls)
python test_api.py

# Frontend build & lint
cd frontend && npm run build && npm run lint
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/arjun-singhal08">Arjun Singhal</a> · Business AI Systems @ NUS</sub>
</div>
