# Usman Bari

**AI engineer building agents that can prove they work.**

I design agents, retrieval systems and healthcare AI, and test them against real baselines. I work part-time at Acme One and am in my final year of computer science at FAST-NUCES, Islamabad.

[Portfolio](https://usmanbari-portfolio.netlify.app/) | [LinkedIn](https://www.linkedin.com/in/usman-bari-0b6806279/) | [Email](mailto:usmanbari2005@gmail.com)

## How I build

```mermaid
flowchart LR
    A["Check-in<br/>AI"] --> B["Compare with record<br/>Rules"] --> C["Decide urgency<br/>Rules"] --> D["Verify<br/>Rules"] --> E["Explain<br/>AI"] --> F["Review<br/>Doctor"]
```

This is the pipeline behind ChronicCare AI. The model handles language, rules make the decision, and a doctor reviews risky or unclear cases.

## Selected work

| Project | What it does | Result |
|---|---|---|
| **ChronicCare AI** (private, [ask for a demo](mailto:usmanbari2005@gmail.com?subject=ChronicCare%20AI%20demo)) | Clinical check-in and triage on LangGraph, with FHIR records, voice input and guideline RAG. I lead a team of three | 92% correct on 51 synthetic check-ins, all 3 emergencies caught |
| [Mizan AI](https://github.com/UsmanBari/mizan-ai) ([live](https://mmizan-ai.netlify.app/)) | Agent that answers questions on Pakistan Stock Exchange filings and cites the page | 88% correct on 243 questions, against about 58% for standard RAG |
| [Clinical trial screener](https://github.com/UsmanBari/trial-eligibility-transformer) ([demo](https://youtu.be/yTGi0hUCeyk)) | Qwen2.5-1.5B fine-tuned with LoRA to check patients against trial rules | Test accuracy from 17% to 72% |
| [Baseerah](https://github.com/UsmanBari/Baseerah-) ([live](https://basseerah.netlify.app/)) | Quran, prayer and Hadith app, built at Acme One | Web app, Android app and offline mosque kiosk |
| [Cutroom](https://github.com/UsmanBari/Cutroom) | Turns written content into short narrated videos | Runs on a laptop without a GPU |
| [Grant disbursement agents](https://github.com/UsmanBari/nhsg-cash-disbursement-ai-2) | A verifier agent and a disbursing agent process grant cases | Policy is decided in code, not by the model |
| [Image restoration studio](https://github.com/UsmanBari/genai-restoration-studio) ([demo](https://youtu.be/AfU6j4_NIp0)) | Autoencoders, a mixture of experts and a GAN | Runs in the browser with FastAPI and React |
| [Enterprise RAG Assistant](https://github.com/UsmanBari/Enterprise-RAG-Knowledge-Assistant) | Answers questions about your PDFs | Cites the page and passage |
| [QueryMind](https://github.com/UsmanBari/QueryMind) | Plain English to SQL, with charts | Retries failed queries by itself |

## Tools I use

**AI:** LangGraph, RAG, LLM evaluation, LoRA, Whisper, ChromaDB  
**Backend:** Python, FastAPI, ASP.NET Core, SQL, Docker  
**Frontend:** TypeScript, React, Next.js, Angular, Tailwind CSS  
**Healthcare:** FHIR R4, SMART on FHIR sandbox
