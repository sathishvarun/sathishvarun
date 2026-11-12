<div align="center">

# Hi, I'm Sathish Sakthivel 👋

### Senior Marketing Automation Leader · Building AI Agents & Workflow Automation

**14+ years in technology & marketing operations** — Oracle Eloqua · Marketo · ON24 · Cvent · Salesforce — now shipping **Generative AI, multi-agent systems and n8n automations** that solve real business problems.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-sathishvarun-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sathishvarun/)
[![Live Demo](https://img.shields.io/badge/Live_Demo-AI_Help_Desk-16A34A?style=for-the-badge&logo=streamlit&logoColor=white)](https://helpdesk.sathishsakthivel.tech)
[![Portfolio](https://img.shields.io/badge/All_Projects-SE--B12-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sathishvarun/SE-B12)

</div>

---

## 🧭 At a glance

| | |
|---|---|
| 💼 **Day job** | Marketing automation & MarTech — campaign operations, CRM integration, demand gen, reporting |
| 🤖 **Building now** | AI agents (AutoGen, CrewAI), RAG apps, n8n workflows, fine-tuned & distilled small LLMs |
| 🚀 **Shipped live** | 2 production multi-agent apps on my own VPS with custom domains |
| 🎓 **Program** | Social Eagle — Gen AI Architect / AI Engineering Program (Batch 12) |
| 📫 **Reach me** | [LinkedIn](https://www.linkedin.com/in/sathishvarun/) |

---

## 👤 About me

I'm a **marketing technology and automation professional with 14+ years of experience** across enterprise campaign operations, marketing automation platforms, CRM integration, demand generation and performance reporting.

My work sits where **marketing strategy, data and technology meet**. I've run complex, multi-region campaign operations, built and optimized automation workflows, and focused on removing repetitive manual work at scale.

Today I'm extending that foundation into **Generative AI, Python and agentic automation** — building working, deployed tools rather than isolated demos.

### 📈 Selected business impact

- ⚙️ **9+ Eloqua workflows automated** to streamline campaign operations
- ⏱️ **50% reduction in campaign cycle time** through workflow optimization
- 🙌 **Up to 85% reduction in manual effort** through automation initiatives
- 🔗 CRM and campaign process improvements, reporting and demand-generation initiatives

---

## ⭐ Featured projects

### 🎧 [SK Soft Technology AI Help Desk](https://github.com/sathishvarun/SE-B12/tree/main/Week5/smart-helpdesk-agents) — **[Live ↗](https://helpdesk.sathishsakthivel.tech)**
Multi-agent employee help desk. A **Router Agent** splits each question by team, team agents answer **only from company policies (ChromaDB RAG)**, sensitive answers go through **human-in-the-loop approval**, and every question is logged as a ticket. Dockerised and deployed on a VPS with Nginx/Traefik.
`AutoGen` `ChromaDB` `Streamlit` `Docker` `VPS`

### 🛎️ [AI Customer Support Desk](https://github.com/sathishvarun/SE-B12/tree/main/Week5/support-desk-project) — **[Live ↗](https://support.sathishsakthivel.tech)**
Three agents in sequence: one answers from model knowledge, one searches the live web with sources, one records the ticket and returns both answers to the customer.
`AutoGen` `Serper` `Streamlit`

### 📣 [Marketing AI Assistant](https://github.com/sathishvarun/SE-B12/tree/main/Week6/Day1-Day2/Marketing_AI_Assistant)
A domain-adapted **Qwen2.5 model fine-tuned with LoRA** on marketing-operations knowledge (incl. Eloqua), grounded with **RAG**, served via **FastAPI** with a Streamlit UI and an evaluation / adapter-comparison suite.
`PEFT/LoRA` `Transformers` `RAG` `FastAPI`

### 🧪 [SLM Distillation: Teacher → Student](https://github.com/sathishvarun/SE-B12/tree/main/Week6/Day3-Day4/slm-distillation)
Knowledge distillation from SmolLM2-360M (teacher) into SmolLM2-135M (student), trained on Apple Silicon and served as a REST API.
`Distillation` `PyTorch (MPS)` `FastAPI`

### 🎵 [Spotify-style Hybrid Music Search](https://github.com/sathishvarun/SE-B12/tree/main/Offline%20Session/Live%20Session%2024-10-2026/spotify-hybrid-search)
Keyword + semantic **hybrid search** over a music catalog with a Qdrant vector DB, FastAPI backend and Streamlit frontend — all in Docker Compose.
`Qdrant` `Hybrid Search` `Docker Compose`

---

## 🗂️ Full project catalog

All code lives in **[SE-B12](https://github.com/sathishvarun/SE-B12)**, organised week by week.

### 🤖 Multi-agent systems
| Project | What it does | Stack |
|---|---|---|
| [AI Help Desk](https://github.com/sathishvarun/SE-B12/tree/main/Week5/smart-helpdesk-agents) | Router + team agents, policy RAG, human approval, ticketing — **live** | AutoGen, ChromaDB, Docker |
| [AI Customer Support Desk](https://github.com/sathishvarun/SE-B12/tree/main/Week5/support-desk-project) | Knowledge + web-search + ticket agents — **live** | AutoGen, Serper |
| [SK Support Hub](https://github.com/sathishvarun/SE-B12/tree/main/Week5/Day3/autogen-support-hub) | 1 head agent routing to 5 department agents (IT, HR, Finance, Sales, Marketing) | AutoGen, Streamlit |
| [Weather News Agent](https://github.com/sathishvarun/SE-B12/tree/main/Week5/Day2/weather-news-agent) | Tool-calling agent returning a 3-line city weather brief | AutoGen, wttr.in, DDG |
| [HR Assistant Agent](https://github.com/sathishvarun/SE-B12/tree/main/Week5/Day1/hr-agent) | First AutoGen agent — writes job descriptions, web + CLI | AutoGen, FastAPI |
| [Customer Support Crew](https://github.com/sathishvarun/SE-B12/tree/main/Week4/Day5/support-agent) | RAG → web → escalation ticket; answered tickets feed the knowledge base | CrewAI, SQLite |
| [Tech Newsletter Crew](https://github.com/sathishvarun/SE-B12/tree/main/Week4/Day4) | Researcher + Writer agents produce a 5-line tech newsletter | CrewAI, Serper |
| [Travel Planner Agent](https://github.com/sathishvarun/SE-B12/tree/main/Week4/Day3) | Recommends 3 places to visit in any city with tips | CrewAI |

### 🔄 n8n workflow automation
| Project | What it does |
|---|---|
| [n8n AI Agent Workflows](https://github.com/sathishvarun/SE-B12/tree/main/Week4/Day2) | LinkedIn post writer + reviewer with human approval, Gmail chat agent, Tamil Nadu weather Telegram bot |
| [Telegram AI Agents](https://github.com/sathishvarun/SE-B12/tree/main/Week4/Day1) | Amazon shopping assistant and multi-agent Telegram bots with memory & Google Workspace |
| [AI ETL — Employee Data Cleaning](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day3/N8N%20P1) | Excel → AI cleaning rules → JavaScript → reviewed Excel output |
| [AI Data Routing Workflow](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day3/Workflow2) | AI cleaning + conditional split into Full-time / Contractor files |
| [n8n Setup & First Workflow](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day2) | Self-hosted n8n on Hostinger, first verified workflow |

### 📚 RAG, LLM apps & fine-tuning
| Project | What it does |
|---|---|
| [Marketing AI Assistant](https://github.com/sathishvarun/SE-B12/tree/main/Week6/Day1-Day2/Marketing_AI_Assistant) | LoRA fine-tuned Qwen2.5 + RAG + FastAPI + evaluation |
| [SLM Distillation](https://github.com/sathishvarun/SE-B12/tree/main/Week6/Day3-Day4/slm-distillation) | Teacher → student model distillation, served via API |
| [Hybrid Music Search](https://github.com/sathishvarun/SE-B12/tree/main/Offline%20Session/Live%20Session%2024-10-2026/spotify-hybrid-search) | Keyword + vector search with Qdrant, Dockerised |
| [Graph RAG + Guardrails](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day1) | Neo4j knowledge graph Q&A with toxic-language guardrails |
| [SK Mini Mart Shopping Assistant](https://github.com/sathishvarun/SE-B12/tree/main/Week2/Day5) | Conversational RAG shopping assistant with chat memory |
| [Multi-PDF RAG Assistant](https://github.com/sathishvarun/SE-B12/tree/main/Week2/Day4) | Upload several business PDFs and chat across them |
| [Traced RAG Pipeline](https://github.com/sathishvarun/SE-B12/tree/main/Week2/Day3) | LangChain ingestion → Chroma → retrieval, with tracing |
| [Prompt Engineering](https://github.com/sathishvarun/SE-B12/tree/main/Week2/Day1) | Prompting techniques with a meal-plan case study |

### 🐍 Python automation & foundations
| Project | What it does |
|---|---|
| [Employee Data ETL (Python + AI)](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day3/AI%20Autmation%20using%20Python) | Clean & validate Excel records; privacy-safe AI normalisation |
| [Feedback Sentiment Automation](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day4) | Classify reviews and draft customer replies with OpenAI |
| [News Headlines Scraper](https://github.com/sathishvarun/SE-B12/tree/main/Week3/Day5) | Top-5 BBC headlines with requests + BeautifulSoup, Docker run |
| [FastAPI & Streamlit basics](https://github.com/sathishvarun/SE-B12/tree/main/Week1/Day4) | First REST API and UI |
| [Local models with Ollama / Transformers](https://github.com/sathishvarun/SE-B12/tree/main/Week1/Day5) | Running models locally |

---

## 🛠️ Tech stack

**Marketing technology**
![Eloqua](https://img.shields.io/badge/Oracle_Eloqua-F80000?style=flat-square&logo=oracle&logoColor=white)
![Marketo](https://img.shields.io/badge/Marketo-5C4C9F?style=flat-square&logo=adobe&logoColor=white)
![ON24](https://img.shields.io/badge/ON24-1E3A8A?style=flat-square)
![Cvent](https://img.shields.io/badge/Cvent-00A3E0?style=flat-square)
![Salesforce](https://img.shields.io/badge/Salesforce-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=flat-square&logo=microsoftexcel&logoColor=white)

**AI & agents**
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![AutoGen](https://img.shields.io/badge/AutoGen-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF5A50?style=flat-square)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)

**Automation, data & deployment**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=flat-square&logo=neo4j&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

---

## 🎯 What I'm building toward

Combining **enterprise marketing automation expertise with AI-enabled business process automation** — campaign operations, CRM-connected workflows, lead processing, data preparation, reporting and productivity.

Happy to talk about **marketing technology leadership, marketing automation, CRM operations, AI agents and digital transformation**.

<div align="center">

### 📫 Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sathishvarun/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sathishvarun)

**Enterprise marketing experience · Practical AI automation · Continuous innovation**

</div>
