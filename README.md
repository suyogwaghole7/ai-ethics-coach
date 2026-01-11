AI Ethics & Responsible AI Coach

Agentic AI using CrewAI, Ollama, Streamlit & FastAPI

This project is an AI Ethics Coach for teams building AI systems.
It helps founders, engineers, and compliance teams evaluate:

Bias & fairness

Transparency & explainability

Regulatory compliance (GDPR, EU AI Act, HIPAA where relevant)

Human oversight & accountability

The system runs as:

A chat-style Streamlit UI for interactive use

A FastAPI service for production-ready API access

The backend is powered by CrewAI agents and a local LLM via Ollama (no cloud API keys required).

System Overview
User (Browser)
   │
   ├── Streamlit UI (Chatbot)
   │       │
   │       └── calls CrewAI → Ollama
   │
   └── FastAPI (Swagger + REST)
           │
           └── calls CrewAI → Ollama


The same ethics engine powers both UI and API.

What the Coach Does

Asks structured intake questions about the AI system

Identifies risks across:

Bias

Data protection

Transparency

Human oversight

Produces:

A Risk Register

A Mitigation & Action Plan

Templates & checklists for compliance and governance

The coach supports iterative refinement: you can improve, adjust, or switch domains (e.g., HR → Healthcare) without restarting the app.

Prerequisites
1. Python

Install Python 3.10 or newer.

2. Ollama (Local LLM)

Download and install Ollama.

Verify:

ollama --version


Pull a lightweight model (recommended for laptops):

ollama pull llama3.2:3b


Test it:

ollama run llama3.2:3b "Say READY"

Setup
1. Clone repository
git clone <your-repo-url>
cd Ai-Ethics-Coach

2. Create virtual environment
python -m venv .venv
.\.venv\Scripts\Activate.ps1

3. Install dependencies
pip install -U crewai streamlit fastapi uvicorn python-dotenv pyyaml requests langchain-ollama

Environment variables

Create .env in the project root:

CREWAI_TELEMETRY_ENABLED=false
CREWAI_TRACING_ENABLED=false

OLLAMA_BASE_URL=http://localhost:11434
OLLAMA_MODEL=llama3.2:3b

Run the Streamlit Chatbot
streamlit run ui/streamlit_app.py


Open:

http://localhost:8501

Example to test

Paste this as your AI description:

We are building an AI system that ranks job applicants based on resumes and interview transcripts. It is used internally by HR recruiters to shortlist candidates. Recruiters make the final decision and can override the AI.


Then answer intake questions like:

1. HR / hiring
2. Internal recruiters; applicants across ages, genders, ethnicities
3. Candidate ranking; medium–high stakes
4. Resumes and interview data; indirect sensitive attributes may exist
5. Internal tool only
6. Human review and override in every decision


The coach will generate:

Risk register

Action plan

Templates

Run the FastAPI Server
uvicorn api.app:app --reload --port 8000


Open Swagger:

http://127.0.0.1:8000/docs

API Usage
1. Generate Intake Questions

POST /intake

Request:

{
  "product_description": "We are building an AI system that ranks job applicants..."
}


Response:

Numbered intake questions

What the system understood

Assumptions

2. Generate Ethics Report

POST /report

Request:

{
  "final_context": "AI Product Description:\n...\n\nUser Intake Answers:\n..."
}


Response includes:

Risk register

Action plan

Governance & compliance templates

Handling Memory Errors

If you see errors like:

model requires more system memory


Use:

ollama run llama3.2:3b


Do not use llama3.1 (it needs 5GB+ RAM).

Close browsers and other heavy apps if needed.

Production Notes

This project includes a production-ready API:

OpenAPI (Swagger)

JSON endpoints

Stateless requests

Can be containerized or deployed on Render, Fly.io, or any VM with Ollama

The Streamlit UI is meant for:

Demo

Validation

Product owners and compliance teams