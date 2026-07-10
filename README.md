# 🌱 AgriEdge Terminal
 
**Defending the harvest, offline and on the edge.**
 
![Hackathon](https://img.shields.io/badge/Hackathon-Build%20with%20Gemma%202026-1B5E42?style=for-the-badge)
![Offline First](https://img.shields.io/badge/Offline-First-E3A03D?style=for-the-badge)
![Built with](https://img.shields.io/badge/Built%20with-Gemma%20%2B%20Ollama-0F3D2E?style=for-the-badge)
![Stack](https://img.shields.io/badge/Stack-React%20%2B%20Tailwind-2563EB?style=for-the-badge)
 
> Submission for **Build with Gemma — Chukwuemeka Odumegwu Ojukwu University Hackathon 2026**
 
---
 
## Table of Contents
 
- [The Connectivity Problem](#-the-connectivity-problem)
- [The Solution: AgriEdge](#-the-solution-agriedge)
- [Key Features](#-key-features)
- [How We Used Gemma](#-how-we-used-gemma)
- [Installation & Setup](#-installation--setup-offline-execution)
- [The Offline Test](#-the-offline-test)
- [Tech Stack](#-tech-stack)
- [Author](#-author)
- [License](#-license)
- [Acknowledgments](#-acknowledgments)
---
 
## 🛑 The Connectivity Problem
 
Up to 40% of crop yields in emerging markets are lost to preventable pests and diseases, driven by an acute knowledge gap between farmers and modern agronomy. Digital agriculture tools exist to close that gap — but almost all of them share the same fatal flaw: they demand constant, high-speed cloud connectivity.
 
In rural farming communities, internet signal is intermittent at best and simply absent at worst. When the connection drops, so does the farmer's access to expert-level crop knowledge — right when they need it most.
 
## 💡 The Solution: AgriEdge
 
**AgriEdge** is a 100% offline, local-first crop diagnostic terminal and advisory dashboard, purpose-built for rural farming cooperatives.
 
A sleek, modern React interface wraps around a locally hosted Google Gemma model. A farmer types in a chaotic, plain-language symptom description, and within seconds receives a structured, actionable, medical-grade triage card for their crop — with **zero internet connection required**.
 
## 🚀 Key Features
 
| Feature | Description |
|---|---|
| **Zero Cloud Dependency** | No API costs, no network calls — runs perfectly in dead zones. |
| **Local Inference via Gemma** | Uses the structured reasoning of `gemma4:e4b` to turn messy symptom descriptions into strict, standardized JSON output. |
| **Stateful Architecture** | An unkillable background inference process — switch tabs mid-diagnosis without interrupting the model. |
| **Privacy & Speed** | All data stays on the local machine: complete privacy for cooperative records, zero network latency. |
 
## ⚙️ How We Used Gemma
 
Rather than treating Gemma as a generic chatbot, we engineered it as a **strict diagnostic engine**.
 
We use `ollama` to run the lightweight `gemma4:e4b` model directly on the user's own hardware. When a farmer enters a symptom — for example, *"My cassava leaves are twisting and have yellow patches"* — the local Gemma model parses that context and rigidly outputs a standardized JSON object:
 
```json
{
  "diagnosis": "string",
  "confidence_level": "High | Medium | Low",
  "reasoning": "string — why the model reached this diagnosis",
  "treatment_plan": ["step 1", "step 2", "..."],
  "future_prevention": ["tip 1", "tip 2", "..."]
}
```
 
This eliminates free-form, hallucinated chat responses and lets the frontend render clean, actionable triage cards every time.
 
## 🛠️ Installation & Setup (Offline Execution)
 
Running AgriEdge means standing up two things locally: the **Ollama** inference server, and the **React** frontend.
 
### Step 1 — Install & start the local engine (Ollama)
 
1. Download and install [Ollama](https://ollama.com/).
2. Pull the model:
```bash
   ollama run gemma4:e4b
```
 
   Type `/bye` to exit once the download finishes.
 
3. **Critical:** start the Ollama server with CORS enabled, so the React app can talk to it locally.
   **Windows (Command Prompt):**
```bash
   set OLLAMA_ORIGINS="*" && ollama serve
```
