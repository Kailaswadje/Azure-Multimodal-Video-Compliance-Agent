# 🛡️ Brand Guardian AI: Multi-Modal Video Compliance Engine on Azure

An **agentic, multi-modal compliance auditor** for video ads. Give it a YouTube URL and it:

1. downloads the video
2. sends it to **Azure Video Indexer** for speech-to-text and on-screen text (OCR)
3. retrieves the relevant regulatory rules (FTC influencer guidelines and YouTube ad specs) from **Azure AI Search**
4. asks **GPT-4o** to judge the video against those rules

The output is a structured **PASS / FAIL** report with every violation, its category and its severity. The pipeline is orchestrated with **LangGraph**, served through **FastAPI**, and monitored with **LangSmith** and **Azure Application Insights**.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-StateGraph-1C3C3C)
![Azure OpenAI](https://img.shields.io/badge/Azure%20OpenAI-GPT--4o-0078D4?logo=microsoftazure&logoColor=white)
![Azure Video Indexer](https://img.shields.io/badge/Azure-Video%20Indexer-0078D4?logo=microsoftazure&logoColor=white)
![Azure AI Search](https://img.shields.io/badge/Azure-AI%20Search-0078D4?logo=microsoftazure&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-REST%20API-009688?logo=fastapi&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-Tracing-orange)
![uv](https://img.shields.io/badge/uv-package%20manager-DE5FE9)

---

## 📌 The Problem

Brands, agencies and platforms have to check every video ad and influencer post for regulatory problems, for example:

- missing **#ad / sponsorship disclosures**
- **absolute or unproven claims** ("guaranteed results", "100% cure")
- breaches of **platform ad specifications**

Today this is mostly done by people watching hours of footage. Brand Guardian AI automates the first pass. It "watches" the video by reading what is **said** (transcript) and what is **shown** (OCR), then audits both against the actual rulebooks.

---

## 🏗️ Architecture

```
                     ┌────────────────────────────────────────────┐
  POST /audit        │            LangGraph StateGraph            │
  {"video_url": ..}  │                                            │
 ─────────────────►  │  START                                     │
   (FastAPI)         │    │                                       │
                     │    ▼                                       │
                     │  ┌───────────── indexer ───────────────┐   │
                     │  │ 1. yt-dlp  → download YouTube video │   │
                     │  │ 2. Azure Video Indexer upload       │   │
                     │  │ 3. poll until "Processed"           │   │
                     │  │ 4. extract transcript + OCR + meta  │   │
                     │  └──────────────────┬──────────────────┘   │
                     │                     ▼                      │
                     │  ┌───────────── auditor ───────────────┐   │
                     │  │ 5. embed transcript+OCR             │   │
                     │  │ 6. Azure AI Search → top-3 rules    │◄──┼── FTC guide + YouTube
                     │  │ 7. GPT-4o judges against the rules  │   │   ad specs (indexed PDFs)
                     │  │ 8. parse JSON → violations + status │   │
                     │  └──────────────────┬──────────────────┘   │
                     │                     ▼                      │
                     │                    END                     │
                     └─────────────────────┬──────────────────────┘
                                           ▼
                       { status: PASS|FAIL, compliance_results[], final_report }

   Observability:  LangSmith (LLM traces)  +  Azure App Insights (API telemetry)
```

---

## ✨ Key Features

| Feature | How it's done |
|---|---|
| 🎥 **Multi-modal ingestion** | Azure Video Indexer extracts the spoken **transcript** and on-screen **OCR text** |
| 📚 **Rule-grounded auditing (RAG)** | Regulatory PDFs are chunked, embedded with `text-embedding-3-small` and stored in **Azure AI Search** |
| 🧠 **LLM judge** | **GPT-4o** (Azure OpenAI) compares the video content to the retrieved rules and returns strict JSON |
| 🔀 **Stateful orchestration** | **LangGraph** `StateGraph` with a typed `VideoAuditState` and append-only reducers for results and errors |
| 🌐 **Production API** | **FastAPI** `POST /audit` and `GET /health`, with Pydantic request/response validation |
| 🔐 **Keyless Azure auth** | `DefaultAzureCredential` issues the ARM token, which is exchanged for a Video Indexer token |
| 📈 **Observability** | **LangSmith** for LLM tracing, **Azure Monitor OpenTelemetry** for request and error telemetry |
| 📦 **Modern tooling** | `uv` for environments and lockfile, Python 3.12 |

---

## 📂 Project Structure

```
Brand-Guardian-AI/
├── main.py                         # CLI entry point: runs one audit end to end
├── pyproject.toml / uv.lock        # Dependencies (uv)
├── requirements.txt                # Same deps for plain pip
├── Dockerfile                      # Container for the FastAPI service
├── .env.example                    # Template for all Azure / LangSmith settings
└── backend/
    ├── data/
    │   ├── 1001a-influencer-guide-508_1.pdf   # FTC "Disclosures 101" influencer guide
    │   └── youtube-ad-specs.pdf               # YouTube ad specifications
    ├── scripts/
    │   └── index_documents.py      # ETL: PDFs → chunks → embeddings → Azure AI Search
    └── src/
        ├── graph/
        │   ├── state.py            # VideoAuditState + ComplianceIssue (TypedDict)
        │   ├── nodes.py            # indexer node + auditor node (RAG + GPT-4o)
        │   └── workflow.py         # StateGraph: START → indexer → auditor → END
        ├── services/
        │   └── video_indexer.py    # Azure Video Indexer client (auth, upload, poll, extract)
        └── api/
            ├── server.py           # FastAPI app: /audit, /health
            └── telemetry.py        # Azure Monitor OpenTelemetry setup
```

---

## 🔍 How It Works

### 1. Build the knowledge base (`index_documents.py`)
A one-time **ETL** job:
- **Extract:** load each PDF in `backend/data/` with `PyPDFLoader`
- **Transform:** `RecursiveCharacterTextSplitter` (1000 chars, 200 overlap), with each chunk tagged by its `source` file
- **Load:** embed with Azure OpenAI `text-embedding-3-small` and upload to Azure AI Search

Result: **37 chunks** (11 + 26) from the two rulebooks.

### 2. Indexer node: watching the video
`VideoIndexerService` handles the Azure side:
- `DefaultAzureCredential` gets an **ARM token**, which `generateAccessToken` exchanges for a **Video Indexer account token**
- `yt-dlp` downloads the YouTube video locally, and it is uploaded as a **private** video
- the service polls the index every 30s until the state is `Processed`, `Failed` or `Quarantined`
- `extract_data()` flattens the insights JSON into `transcript`, `ocr_text[]` and `video_metadata`

### 3. Auditor node: judging against the rules
- The transcript and OCR text form the **retrieval query**, and the **top-3** rule chunks come from Azure AI Search
- A **"Senior Brand Compliance Auditor"** system prompt includes those rules and asks for strict JSON
- Markdown code fences are stripped with a regex, then the response goes through `json.loads`, which fills `compliance_results`, `final_status` and `final_report`

### 4. Typed graph state
```python
class VideoAuditState(TypedDict):
    video_url: str
    video_id: str
    transcript: Optional[str]
    ocr_text: List[str]
    video_metadata: Dict[str, Any]
    compliance_results: Annotated[List[ComplianceIssue], operator.add]  # append-only
    final_status: str        # PASS | FAIL
    final_report: str
    errors: Annotated[List[str], operator.add]                          # append-only
```

---

## 🚀 Getting Started

### Prerequisites
- Python **3.12** and [uv](https://docs.astral.sh/uv/)
- An Azure subscription with **Azure OpenAI** (a `gpt-4o` and a `text-embedding-3-small` deployment), **Azure AI Search**, **Azure Video Indexer** and, optionally, **Application Insights**
- A LangSmith account (optional, for tracing)

### 1. Clone and install
```bash
git clone https://github.com/Kailaswadje/Brand-Guardian-AI.git
cd Brand-Guardian-AI
uv sync                          # creates .venv and installs everything from uv.lock
# or: pip install -r requirements.txt
```

### 2. Configure secrets
```bash
cp .env.example .env             # then fill in your own Azure / LangSmith values
az login                         # or set AZURE_TENANT_ID / CLIENT_ID / CLIENT_SECRET
```

### 3. Index the rulebooks (run once)
```bash
uv run python backend/scripts/index_documents.py
```

### 4a. Run one audit from the CLI
```bash
uv run python main.py
```

### 4b. Or start the API
```bash
uv run uvicorn backend.src.api.server:app --reload
```
- Swagger docs: `http://localhost:8000/docs`
- Health check: `GET http://localhost:8000/health`

```bash
curl -X POST http://localhost:8000/audit \
  -H "Content-Type: application/json" \
  -d '{"video_url": "https://youtu.be/dT7S75eYhcQ"}'
```

### 4c. Or run in Docker
```bash
docker build -t brand-guardian .
docker run --env-file .env -p 8000:8000 brand-guardian
```

---

## 📟 Example Response

```json
{
  "session_id": "ce6c43bb-c71a-4f16-a377-8b493502fee2",
  "video_id": "vid_ce6c43bb",
  "status": "FAIL",
  "final_report": "Summary of findings...",
  "compliance_results": [
    {
      "category": "Claim Validation",
      "severity": "CRITICAL",
      "description": "Explanation of the violation..."
    }
  ]
}
```
*(This is the response schema; the actual violations depend on the video audited.)*

---

## 🧠 Key Takeaways

- **Multi-modal beats transcript-only.** Disclosures and claims often appear as on-screen text, so OCR matters as much as speech.
- **RAG keeps the judge honest.** The LLM audits against the *retrieved* rules, not its own memory of the regulations.
- **LangGraph state is a contract.** Typed state plus `operator.add` reducers keep data flowing cleanly between nodes.
- **Real cloud auth is part of the job.** The ARM token to Video Indexer token exchange is what production Azure integration looks like.
- **Observability is built in.** LangSmith shows *what the LLM thought*, and App Insights shows *how the service behaved*.

---

## ⚠️ Known Limitations

- **The API blocks while it runs.** `/audit` is `async` but calls the synchronous `graph.invoke()`, and Video Indexer can take minutes. A job queue with `GET /audit/{id}` polling would scale better.
- **Polling never times out.** `wait_for_processing()` loops forever if a video gets stuck in `Processing`.
- **Fixed temp filename.** Every request downloads to `temp_audit_video.mp4`, so two audits running at once would overwrite each other, and the file is not deleted if the upload fails.
- **Long transcripts can break retrieval.** The whole transcript plus OCR is embedded as one query, which can exceed the embedding model's token limit.
- **Hardcoded embedding deployment.** The auditor uses `"text-embedding-3-small"` instead of `AZURE_OPENAI_EMBEDDING_DEPLOYMENT`.
- **Brittle JSON parsing.** If the regex finds no fenced block in a reply that contains backticks, `.group(1)` fails and the audit becomes `FAIL`. Azure OpenAI's JSON mode or structured output would be more reliable.
- **`timestamp` is never filled.** `ComplianceIssue` defines it, but violations aren't linked back to video time.
- **YouTube only.** Other URLs are rejected.

---

## 🔮 Roadmap

- [ ] Background jobs (Celery or Azure Queue) with a status endpoint
- [ ] Timeout and backoff when polling Video Indexer
- [ ] Unique temp files per session (`tempfile`) and cleanup in `finally`
- [ ] Chunk the transcript and retrieve rules per segment, then attach **timestamps** to violations
- [ ] Structured output (Pydantic schema) instead of regex plus `json.loads`
- [ ] A human-in-the-loop review node for `WARNING`-level findings
- [ ] A Streamlit dashboard for uploading videos and browsing reports
- [ ] Deploy to Azure Container Apps

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Orchestration | LangGraph, LangChain |
| LLM / Embeddings | Azure OpenAI GPT-4o, `text-embedding-3-small` |
| Video intelligence | Azure Video Indexer (speech-to-text, OCR) |
| Vector store | Azure AI Search |
| API | FastAPI, Uvicorn, Pydantic |
| Ingestion | yt-dlp, PyPDF |
| Auth | Azure Identity (`DefaultAzureCredential`) |
| Observability | LangSmith, Azure Monitor OpenTelemetry |
| Tooling | uv, Docker, Python 3.12 |

---

## 📚 Knowledge Sources

- FTC: *Disclosures 101 for Social Media Influencers*
- YouTube: *Ad specifications*

These rulebooks are included only as retrieval sources for the demo. Check each source's terms before you redistribute them.

---

## 👤 Author

**Kailas Wadje**
MSc Data Science & AI, University of Liverpool

- GitHub: [@Kailaswadje](https://github.com/Kailaswadje)
- LinkedIn: [linkedin.com/in/kwadaje](https://www.linkedin.com/in/kwadaje/)

---

## 🙏 Acknowledgements

Built as part of the **Learnbay GenAI / Agentic AI programme** capstone project.

---

⭐ If this project helped you think about AI for compliance, consider giving it a star!
