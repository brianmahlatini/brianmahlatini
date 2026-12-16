<h1 align="center">Hi, I'm Brian Mahlatini 👋</h1>

<h3 align="center">Artificial Intelligence Engineer &nbsp;·&nbsp; Generative AI Engineer &nbsp;·&nbsp; Applied AI Engineer</h3>

<h3 align="center">Machine Learning Engineer &nbsp;·&nbsp; Data Scientist</h3>

<p align="center"><em>Production LLM &amp; Agentic Systems</em></p>

<p align="center">
  <strong>Python</strong> · <strong>PyTorch</strong> · <strong>scikit-learn</strong> · <strong>XGBoost</strong> · <strong>LightGBM</strong> · <strong>FastAPI</strong> · <strong>SQL</strong>
  <br>
  <strong>LLMs</strong> · <strong>RAG</strong> · <strong>AI Agents</strong> · <strong>Fine-Tuning (LoRA/QLoRA · YOLO)</strong> · <strong>n8n</strong> · <strong>MLOps</strong> · <strong>AWS</strong> · <strong>Azure</strong>
</p>

<p align="center">
  📍 Cape Town, South Africa &nbsp;•&nbsp; 🌍 Open to <strong>Remote · Relocation · Contract · Full-Time</strong>
</p>

***

I build **production systems that actually run** — generative AI systems, ML models and AI agents — not demos, not notebooks. Systems that handle real traffic, fail safely, and leave an audit trail.

> **A note on the projects: these repositories are portfolio versions of the kind of systems I build for companies. Client data is confidential and can't be shared publicly, so each project is rebuilt on non-confidential data that mirrors real business scenarios — and every repo's README states exactly what data it uses.**

My work spans three connected areas:

**🧠 Machine Learning & Data Science** — Classification, forecasting, recommendation, churn and risk scoring with **scikit-learn, XGBoost, LightGBM and PyTorch** — with leakage-free feature engineering, statistical analysis and A/B testing, threshold optimisation tied to business cost, **SHAP** explainability, and **MLflow**-tracked deployment rather than models that die in a notebook.

**🤖 AI Agents & LLM Engineering** — Agentic pipelines that classify, reason, and act: multi-agent panels with disagreement detection, **RAG** grounded in real knowledge bases, structured output contracts, tool calling, and prompt engineering built around **confidence floors** rather than blind trust. I work with **Claude and OpenAI APIs**, and fine-tune open models with **LoRA/QLoRA** on Hugging Face when an API call isn't the right answer.

**⚡ Workflow Automation** — Large-scale **n8n** pipelines (40–113 nodes) that move work end to end: multi-source intake, parallel enrichment, deterministic pre-scoring that gates LLM spend, confidence-based routing, idempotent writes, and quarantine paths so nothing is ever silently dropped.

The thread running through all of it is **reliability and safety engineering**: *idempotency, data-quality gates, confidence thresholds, explicit autonomy boundaries, quarantine fallbacks, append-only audit rows, and human-in-the-loop escalation* — the things that decide whether an application, a data pipeline, a dashboard or an AI system survives contact with real users.

***

## 💼 Experience

### **Software Engineer & AI**
**Genius Humans** · Full-time · Hybrid · Cape Town, South Africa · *Jun 2024 – Present*

Developing enterprise AI applications, Generative AI solutions and intelligent business automation systems. Focused on integrating large language models, AI agents and enterprise systems to solve operational problems through reliable, production-oriented applications.

**Generative AI & LLM Engineering**

- Design and develop **Generative AI applications** using **OpenAI and Anthropic Claude APIs** for intelligent information processing, business assistance and automated workflows
- Engineer prompts, structured outputs, **function calling and tool-calling** mechanisms to enable LLMs to interact with external systems and execute defined operations
- Architect **Retrieval-Augmented Generation (RAG)** solutions connecting language models to internal knowledge sources, policy documentation and live system-of-record APIs
- Develop retrieval pipelines involving document ingestion, text extraction, chunking, embeddings, vector search and contextual response generation
- Build multi-step AI workflows combining LLM reasoning, external tools, databases and enterprise applications
- Implement **confidence-based routing**, output validation and controlled autonomy to manage uncertain AI responses
- Integrate **AI agents** with business systems through approved tools and API interfaces
- Apply **human-in-the-loop** review mechanisms where AI-generated decisions require verification or approval

**Machine Learning & Data Science**

- Develop machine learning solutions using Python to address classification, prediction and business decision-support problems
- Perform data preparation, cleaning, exploratory analysis, feature engineering, model training and validation
- Build predictive models using **scikit-learn, XGBoost and LightGBM**
- Apply classification techniques to fraud detection and other predictive analytics use cases
- Evaluate models using precision, recall, F1-score, ROC-AUC and PR-AUC, selecting metrics appropriate to each business problem
- Use **SHAP** and feature-importance analysis to interpret model behaviour and understand the variables influencing predictions
- Explore customer analytics, behavioural patterns and recommendation-engine approaches
- Integrate machine learning capabilities into backend applications through API-based prediction services

**AI Automation & n8n Workflow Engineering**

- Architect and maintain complex **n8n automation pipelines**, including workflows containing approximately 40–113 nodes
- Build multi-source intake, parallel enrichment and conditional processing workflows connecting business applications, APIs, databases and AI services
- Implement idempotent operations, validation, retry mechanisms and exception-handling strategies
- Design quarantine and controlled replay paths to isolate failed records and support recovery
- Integrate LLMs into automated workflows for information extraction, classification, summarisation and decision support
- Develop enterprise integrations involving Microsoft Graph, helpdesk platforms, payment gateways, identity verification and banking-related services
- Implement webhook integrations and HMAC-based request verification where required
- Establish per-run metrics, logging and execution traceability for monitoring and troubleshooting
- Diagnose complex automation failures and improve workflow reliability through structured investigation and recovery mechanisms

**Backend & AI Application Engineering**

- Develop **Python and FastAPI** services that expose AI capabilities through REST APIs
- Integrate AI applications with PostgreSQL, MongoDB, external APIs and enterprise platforms
- Implement request validation, structured data exchange and exception management
- Use Docker and cloud-based infrastructure to package and support application components
- Apply software engineering practices to improve the reliability, maintainability and scalability of AI applications

> **Core Technologies:** Python · FastAPI · OpenAI API · Anthropic Claude API · LLMs · Generative AI · RAG · AI Agents · Tool Calling · Structured Outputs · scikit-learn · XGBoost · LightGBM · SHAP · Pandas · n8n · PostgreSQL · MongoDB · REST APIs · Webhooks · Docker · AWS · Git

---

### **AI Solutions Builder**
**KGA Life** · Contract · Remote-based project · Stellenbosch, Western Cape, South Africa · *Jul 2025 – Sep 2026*

Delivered applied AI solutions for insurance operations through a remote-based contract engagement. Focused on intelligent claims document processing, automated information extraction, AI-assisted verification and integration of intelligent systems into insurance business workflows. *This was a separate contract engagement undertaken concurrently with my full-time position at Genius Humans.*

**Applied AI & Insurance Document Intelligence**

- Developed an **AI-powered insurance claims document processing** solution using Python and FastAPI
- Designed document ingestion and extraction pipelines to transform information from insurance documents into structured data
- Implemented automated extraction of relevant information to support claims-related processing and verification
- Developed validation mechanisms to check extracted information against expected business requirements
- Established **confidence thresholds** to identify incomplete, inconsistent or uncertain extraction results
- Implemented **human-in-the-loop review**, routing low-confidence results to human reviewers instead of allowing uncertain AI outputs to proceed automatically
- Connected AI document processing services with insurance application functionality and operational workflows
- Applied structured processing and exception handling to manage incomplete documents and extraction errors

**RAG & AI-Powered Information Retrieval**

- Implemented retrieval-related functionality using **Pinecone and Supabase** to support access to relevant information
- Worked with document-based knowledge retrieval approaches to make business information accessible to AI-powered applications
- Integrated OpenAI-powered functionality into document and information-processing workflows
- Connected AI processing capabilities with backend services and application data

**Insurance System Integrations**

- Developed Python and FastAPI backend services connecting AI functionality with insurance systems
- Worked on integrations involving policy administration, identity verification and bank-account validation
- Integrated Netcash payment functionality into relevant business workflows
- Worked on a Department of Home Affairs (DHA) death-status verification API integration supporting insurance-related checks
- Connected application services with external providers and databases to support controlled information exchange
- Implemented validation and error-handling mechanisms around external service integrations

**Intelligent Workflow Automation**

- Developed the **Bingo n8n workflow** connecting Microsoft Outlook, FastAPI and Freshdesk
- Automated information transfer between email, backend processing and customer support systems
- Integrated API-driven operations into multi-step workflows supporting insurance business processes
- Contributed to an insurance claims application using React and Supabase
- Used AWS S3 for document and file storage integration
- Investigated and resolved n8n performance problems, including an out-of-memory issue
- Performed application debugging, integration testing and workflow troubleshooting

**Achievement:** 🏆 Won **first place in KGA Life's internal AI competition**, achieving a score of **92/100**

> **Core Technologies:** Python · FastAPI · OpenAI API · Applied AI · Document Intelligence · RAG · Pinecone · Supabase · n8n · Microsoft Outlook · Freshdesk · React · AWS S3 · REST APIs · Netcash · Docker

---

### **Software Engineer – AI & Backend Development**
**Wenzhou Hams Information Technology Company Limited** · Remote · Wenzhou, Zhejiang, China · *Oct 2021 – Jun 2024*

Worked remotely on software development and AI-related application projects alongside a four-year Bachelor of Engineering degree in Computer Science at Wenzhou University. Contributed to the development of intelligent application functionality, machine learning-related solutions, data-processing components and backend services.

**Artificial Intelligence & Machine Learning Development**

- Contributed to AI-oriented application development using Python and machine learning techniques
- Worked with structured datasets and data-processing workflows to prepare information for analytical and machine learning applications
- Applied data cleaning, preprocessing and feature preparation techniques to support model development
- Worked with machine learning approaches for predictive analysis, classification and data-driven application functionality
- Applied Python-based AI and machine learning libraries to develop and integrate intelligent application components
- Supported the integration of model-related functionality into backend applications and API services
- Worked with application data and model outputs to support automated processing and intelligent functionality

**AI Application Backend Development**

- Developed backend services using Python, FastAPI and Django to support AI-enabled application functionality
- Built REST APIs to expose application services, process requests and connect AI components with other system modules
- Implemented server-side application logic, data validation and structured request and response handling
- Used Node.js and Express to develop backend services and integrate application components
- Connected AI-related processing functionality with databases and other application services
- Developed reusable backend components to support maintainable application architecture

**Data Engineering & Database Development**

- Designed and maintained database structures supporting application data and AI-related processing requirements
- Developed SQL queries for data retrieval, transformation and application operations
- Worked with PostgreSQL and MongoDB for relational and document-oriented data storage
- Optimised SQL queries, database access patterns and indexing to improve data retrieval performance
- Contributed to approximately 20–30% improvement in database query efficiency through SQL and database optimisation
- Implemented data validation and consistency checks to improve the reliability of application data

**API Integration & Software Engineering**

- Integrated backend applications with external APIs and third-party services
- Developed data-processing functionality to transform and validate information exchanged between application components
- Implemented structured data exchange between services to support reliable application workflows
- Used Docker and Git to support application development and source-code management
- Participated in software implementation, debugging, testing and maintenance
- Managed remote development responsibilities while completing undergraduate Computer Science studies

> **Core Technologies:** Python · Machine Learning · AI Application Development · FastAPI · Django · Node.js · Express · PostgreSQL · MongoDB · SQL · REST APIs · Pandas · Docker · AWS · Git

***

## 🤖 Production Automation & Agentic Systems

*Seven production-grade n8n workflow showcases — each with full architecture documentation, decision-path tables, honest design trade-offs, and runnable demos.*

### 🔹 [Multi-Agent Support Triage Orchestrator](https://github.com/brianmahlatini/Northwind-Cloud-Multi-Agent-Support-Triage-Orchestrator-)
**`n8n`** **`Multi-Agent`** **`HMAC`** **`PII Redaction`** — **66 nodes**

Multi-agent consensus pipeline with **signature verification**, parallel enrichment, a **weighted agent panel**, a **disagreement index** that forces human review when agents diverge, and a **self-healing dead-letter replay** path.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Idempotent Financial Reconciliation Engine](https://github.com/brianmahlatini/Idempotent-Financial-Reconciliation-Engine)
**`n8n`** **`Reconciliation`** **`Idempotency`** — **44 nodes**

Scheduled **three-way reconciliation** across payment providers and a card gateway. Deterministic **GL cross-reference with 0.01 tolerance**, exposure-banded routing, and **suspense-account parking** for unmatched exposure.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Real-Time E-Commerce Order Intelligence Pipeline](https://github.com/brianmahlatini/Real-Time-E-Commerce-Order-Intelligence-Pipeline)
**`n8n`** **`Fraud Scoring`** **`LLM Cost Gate`** — **43 nodes**

**Dual-mode intake** (webhook + batch sweep), parallel risk/inventory/shipping enrichment, a **deterministic fraud prescorer that gates LLM spend**, and confidence-gated fulfilment routing.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [AI-Powered HR Candidate Screening Pipeline](https://github.com/brianmahlatini/AI-Powered-HR-Candidate-Screening-Pipeline)
**`n8n`** **`Bias Shield`** **`Structured LLM Output`** — **40 nodes**

A **bias shield** scrubs PII and detects protected-attribute language ***before*** inference; the scorer only ever sees a scrubbed CV, and **any bias flag forces unconditional human review**.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Multi-Channel Customer Support Triage & Auto-Resolution](https://github.com/brianmahlatini/Multi-Channel-Customer-Support-Triage-Auto-Resolution-Engine)
**`n8n`** **`Intent Classification`** **`SLA Engine`** — **47 nodes**

Webhook + email intake, language detection, sentiment scoring, **KB-powered auto-resolution**, and **SLA clocks scaled by tier and urgency** — with complaints and non-English traffic **always** escalating to a human.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Claims Confidence-Gated Document Extraction](https://github.com/brianmahlatini/Claims-Confidence-Gated-Document-Extraction)
**`n8n`** **`OCR`** **`Confidence Floors`**

Document extraction with **per-field confidence floors** — anything below threshold routes to human verification rather than silently entering the system.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [IBU Claims Self-Healing Ingest Pipeline](https://github.com/brianmahlatini/IBU-Claims-Self-Healing-Ingest-Pipeline)
**`n8n`** **`Self-Healing`** **`Retry & Backoff`**

Claims ingest with **automatic fault recovery** — failed records are quarantined, diagnosed, and replayed rather than silently dropped, with **exponential backoff** and an append-only failure ledger.

> ***Design principles shared across all seven:***
> *idempotency-first · parallel enrichment · rules before models with a measurable LLM cost gate · confidence floors · explicit autonomy boundaries · append-only audit rows · quarantine fallbacks · per-run metrics*

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Incident Triage with Gemini](https://github.com/brianmahlatini/incident-triage-gemini)
**`Python`** **`FastAPI`** **`React`** **`TypeScript`** **`Gemini (Vertex AI)`**

Turns an unstructured operational incident report into a **validated, structured triage record** — category, summary, priority, recommended next action and an **explicit decision on whether a human must review it**. Gemini is measured against a keyword baseline, and a **deterministic offline provider** lets the whole system run with no credentials.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Multi-Agent Financial Intelligence Platform](https://github.com/brianmahlatini/Multi-Agent-Financial-Intelligence-Platform)
**`Python`** **`FastAPI`** **`Agent Workflow`** **`Pandas`** **`PostgreSQL`** **`React`** **`TypeScript`** **`Plotly`**

An AI analyst workspace where specialised agents handle research, data normalisation, ratio analysis, risk review and report writing. **Financial ratios and trends are calculated in Python, not guessed by the LLM**; reports carry **source citations**, multi-year historical comparisons, a JSONL audit log, and a **human approve/reject step** before anything is finalised.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [AI Cybersecurity Threat Detection & Response Agent](https://github.com/brianmahlatini/AI-Cybersecurity-Threat-Detection-and-Response-Agent)
**`Python`** **`FastAPI`** **`scikit-learn`** **`Isolation Forest`** **`React`** **`PostgreSQL`** **`Docker`**

Security-operations platform that scores events with **explainable rules plus an Isolation Forest anomaly score**, correlates them into incidents by user and source IP, enriches them against a threat-intelligence IOC feed, and prepares response recommendations (deterministic by default, optional OpenAI assessment). **Containment is simulated and always requires human approval.** Built on synthetic security events with tests.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [Multimodal AI Customer Support Agent](https://github.com/brianmahlatini/Multimodal-AI-Customer-Support-Agent)
**`Python`** **`FastAPI`** **`Multimodal LLM`** **`Speech-to-Text`** **`PostgreSQL`** **`Redis`** **`React`** **`Docker`**

Support automation across text, voice recordings, screenshots and uploaded documents: transcription, **intent and sentiment detection**, account lookup, resolution recommendations and ticket creation, with a **human-handover policy**, conversation memory and an audit trail, plus a React case-triage console. Provider abstraction runs in mock mode or with OpenAI.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [AI ModelOps & LLM Observability Platform](https://github.com/brianmahlatini/AI-ModelOps-and-LLM-Observability-Platform)
**`Python`** **`FastAPI`** **`React`** **`PostgreSQL`** **`Prometheus`** **`Grafana`** **`OpenTelemetry`** **`Docker`**

Operator dashboard ("Sentinel") for running AI applications in production: LLM **request tracing, token and cost accounting, latency (P95) and reliability metrics**, model and provider comparison, a **prompt-version registry**, quality and hallucination-risk signals, and **drift and threshold alerts** from consecutive 14-day windows. Exposes Prometheus metrics with a provisioned Grafana dashboard, optional OpenTelemetry/Langfuse-compatible export, tests and CI. Seeded with synthetic traces; the evaluator is a disclosed heuristic, not a production safety control.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [AI Triage Console](https://github.com/brianmahlatini/AI-Triage-Console)
**`Django REST Framework`** **`React`** **`PostgreSQL`** **`Docker`** — **27 tests**

Multi-tenant support triage where an LLM classifier acts only inside limits it cannot exceed. Five ordered **autonomy rules** in one enforcement point, **idempotent intake** enforced by a database constraint, **rules-before-models** pre-scoring that skipped inference on 7 of 10 tickets, and an **append-only audit trail** with no update or delete path.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔹 [AI SaaS Automation Platform](https://github.com/brianmahlatini/AI-SAAS-AUTOMATION-PLATFORM)
**`Next.js`** **`Node.js`** **`Redis`** **`BullMQ`** **`Stripe`** **`OpenAI`**

AI-powered workflow automation with a **distributed execution engine** and interfaces for configuring and running automated workflows. Scalable background processing on **BullMQ** queues, real-time run tracking over **WebSockets**, token-based usage metering, and **Stripe subscription plus usage-based billing**.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

***

## 🧠 Machine Learning, Data Science & AI Projects

*Data science and machine learning work — customer analytics and A/B testing, churn, fraud, forecasting and recommendation modelling, NLP and computer vision (YOLO), statistical analysis, uplift modelling and explainability — alongside RAG and LLM systems. Several of these ship as full-stack applications — FastAPI services with React dashboards over them — so the model or pipeline is reachable by a real user, not just a notebook.*

### 🔸 [Fraud Detection System — Real-Time ML Risk Scoring](https://github.com/brianmahlatini/Fraud-Detection-System)
**`Python`** **`LightGBM`** **`XGBoost`** **`SHAP`** **`FastAPI`** **`PostgreSQL`**

Millisecond transaction scoring. Logistic Regression, Random Forest, XGBoost and LightGBM compared on **PR-AUC — 0.871 best**, detecting **~93% of fraudulent transactions on unseen data**, with **SHAP explainability** and Postgres-backed audit logging behind a production inference API.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Customer Analytics & A/B Testing Platform](https://github.com/brianmahlatini/Customer-Analytics-AB-Testing-Platform)
**`Python`** **`scikit-learn`** **`FastAPI`** **`React`** **`Docker`**

**RFM segmentation**, clustering, churn prediction, **CLV modelling**, cohort and funnel analysis, market basket analysis and **A/B testing** — with **leakage-free feature engineering** throughout, and predictive models exposed through FastAPI and React dashboards.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [RAG Document Q&A Platform (Tesla ChatBot)](https://github.com/brianmahlatini/RAG-Document-QA-Platform-Tesla-ChatBot)
**`FastAPI`** **`OpenAI`** **`FAISS`** **`TF-IDF`** **`React`**

Retrieval-augmented question answering over uploaded PDFs. **TF-IDF retrieval with optional FAISS acceleration**, with OpenAI generating context-aware answers from retrieved passages. Includes a **multilingual translation pipeline**, auth, RBAC, rate limiting, structured logging, audit logs, exports and an admin analytics dashboard.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Recommendation Engine](https://github.com/brianmahlatini/Recommendation-Engine)
**`Python`** **`Matrix Factorization`** **`Neural CF`** **`FastAPI`**

Collaborative filtering, **SVD**, **neural collaborative filtering** and popularity baselines — evaluated with **Leave-One-Out validation, Hit Rate, Precision@K, NDCG@K** and catalogue coverage. Shared feature pipelines **eliminate train/serve skew**.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Customer Churn Prediction Platform](https://github.com/brianmahlatini/Customer-Churn-Prediction-Platform)
**`Python`** **`scikit-learn`** **`XGBoost`** **`FastAPI`**

End-to-end churn modelling with **leakage-aware feature engineering**, class-imbalance handling, threshold optimisation tied to retention cost, and a served inference endpoint.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Demand Forecasting Platform](https://github.com/brianmahlatini/Demand-Forecasting-Platform)
**`Python`** **`Prophet`** **`Time Series`** **`FastAPI`**

Time-series forecasting with **trend, seasonality and stationarity analysis**, strict **time-based train/test splitting** to prevent lookahead bias, and MAPE/MAE/RMSE evaluation.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Customer Analytics & A/B Testing Experimentation Platform](https://github.com/brianmahlatini/Customer-Analytics-A-B-Testing-Experimentation-Platform)
**`Python`** **`Statistics`** **`Uplift Modelling`** **`FastAPI`** **`React`** **`PostgreSQL`**

Decides whether a campaign or product change *actually* improves outcomes. **Power analysis** for sample size and duration, z-tests and Welch tests with 95% confidence intervals, **sample-ratio-mismatch detection** (chi-square), data-quality checks, guardrail metrics, and a **T-learner uplift model** with segment-level CATE ranking for targeting — ending in a clear launch recommendation on a React dashboard. Built on generated experiment data.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Retail Sales & Demand Forecasting Platform](https://github.com/brianmahlatini/Retail-Sales-Demand-Forecasting-Platform)
**`Python`** **`SARIMA`** **`LightGBM`** **`FastAPI`** **`React`**

Product-store demand forecasting that benchmarks a seasonal-naive baseline, **SARIMA**, Random Forest and **LightGBM** on a strict time-based split with lag and rolling features, adds **prediction intervals**, and converts forecasts into **inventory actions** (days of cover, stockout and overstock probability). Built on generated retail data.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Intelligent Fraud Detection & Risk Scoring System](https://github.com/brianmahlatini/Intelligent-Fraud-Detection-Risk-Scoring-System)
**`Python`** **`XGBoost`** **`SHAP`** **`FastAPI`** **`React`** **`Docker`**

Scores each transaction on a **0–1000 risk scale** with class-weighted training, Logistic Regression, Random Forest, Gradient Boosting and XGBoost compared, and **cost-aware threshold tuning** that weighs fraud loss against analyst review cost. SHAP explanations and a React monitoring dashboard support analyst investigation. Trained on a generated, heavily imbalanced dataset.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Customer Profitability, Churn & Retention Prediction](https://github.com/brianmahlatini/Customer-Profitability-Churn-Retention-Prediction)
**`Python`** **`XGBoost`** **`SHAP`** **`FastAPI`** **`React`**

Predicts 90-day churn, estimates **customer profitability** (revenue minus attributable cost) and segments customers by commercial value, with **probability calibration**, ROC-AUC, PR-AUC and Brier score. Reason codes explain churn drivers and retention work is **ranked by expected financial value**.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Customer Feedback Intelligence & Sentiment Analysis](https://github.com/brianmahlatini/Customer-Feedback-Intelligence-Sentiment-Analysis)
**`Python`** **`NLP`** **`XGBoost`** **`TF-IDF`** **`Hugging Face`** **`FastAPI`** **`React`**

NLP pipeline for reviews, tickets and surveys: TF-IDF + Logistic Regression baseline against Random Forest and **XGBoost sentiment classifiers**, a **complaint-category classifier**, an optional Hugging Face transformer comparison, and a Plotly dashboard that surfaces recurring complaints and the feedback that needs human review.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Sales Recommendation & Next-Best-Product Engine](https://github.com/brianmahlatini/Sales-Recommendation-Next-Best-Product-Engine)
**`Python`** **`Gradient Boosting`** **`FastAPI`** **`React`**

Recommends the next product to offer each customer by predicting **45-day purchase probability**, blended with similarity and business-value ranking signals. Evaluated with **Precision@K, Recall@K, NDCG@K**, ROC-AUC and average precision, and shown with expected business impact on a React dashboard.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [YOLO-Based Retail Product Detection & Sales Forecasting](https://github.com/brianmahlatini/YOLO-Based-Retail-Product-Detection-Sales-Forecasting)
**`Python`** **`YOLO`** **`Computer Vision`** **`scikit-learn`** **`FastAPI`** **`React`**

**Computer vision meets demand planning:** a YOLO-format shelf-image dataset and product-detection service turn visible shelf counts into planning signals, feeding a separate supervised model (Random Forest vs Gradient Boosting, evaluated on MAE, RMSE and WAPE) that predicts next-period sales and potential stock shortages.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [YOLO-Based Medical Image Abnormality Detection](https://github.com/brianmahlatini/YOLO-Based-Medical-Image-Abnormality-Detection)
**`Python`** **`YOLO`** **`Ultralytics`** **`XGBoost`** **`FastAPI`** **`React`**

Detects and **localises suspected abnormalities** in chest X-ray-like images: YOLO-format bounding-box annotations, an optional **Ultralytics YOLO training path**, a supervised classifier (Random Forest vs XGBoost), precision, recall, **mAP@50 and mAP@50-95** evaluation, and a React upload interface returning probabilities with boxes and confidence. Experimental research system on generated images — not a diagnostic tool.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [Drug Recommendation & Treatment Decision Support System](https://github.com/brianmahlatini/Drug-Recommendation-Treatment-Decision-Support-System)
**`Python`** **`FastAPI`** **`React`** **`XGBoost`** **`TF-IDF`** **`PostgreSQL`** **`Docker`**

Clinical decision-support prototype that ranks candidate treatments for a patient profile using **TF-IDF and cosine-similarity matching**, rule alignment and outcome models (Random Forest, XGBoost), with **contraindication, allergy and drug-interaction checks** and a transparent explanation trail for every recommendation. Prototype on synthetic data, not a prescribing tool.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [AI Knowledge Base Platform](https://github.com/brianmahlatini/AI-Knowledge-Base-Platform)
**`Next.js`** **`PostgreSQL`** **`pgvector`** **`Prisma`** **`OpenAI`**

A Notion-plus-ChatGPT style workspace: rich-text documents, **embeddings with pgvector for semantic search**, document-aware **AI Q&A over a user's own content**, AI summaries, share links and version history on every save.

**📌 Portfolio version: built on non-confidential data that mirrors a real business scenario — the repo README states exactly what data it uses.**

### 🔸 [vecsearch — Vector Similarity Search Library](https://github.com/brianmahlatini/vecsearch)
**`C++20`** **`AVX2/FMA`** **`IVF`** **`k-means`**

Exact (flat) and approximate (**IVF**) k-nearest-neighbour search over float32 embeddings, with runtime-dispatched **AVX2/FMA kernels**, cache-tiled multithreaded batch search and zero-copy `mmap` index loading. On its 100k × 128-dimension benchmark, IVF reaches **recall@10 of 0.967 at about 50× the throughput of flat search** — the retrieval layer underneath RAG, built from first principles.

***

## 🛠️ Tech Stack

| | |
|---|---|
| **Languages** | **Python** · **SQL** · TypeScript · JavaScript |
| **AI & LLM Systems** | RAG · AI Agents & Tool Calling · Prompt Engineering · Structured Output · Claude API · OpenAI API · LLMs · LangChain · MCP · Hugging Face · **LoRA/QLoRA Fine-Tuning** · **YOLO Fine-Tuning (Object Detection)** · Llama 3 · BERT · Vector Databases (Pinecone, FAISS) · Vector Embeddings · Semantic & Similarity Search · Information Retrieval · Document Chunking · Reranking · TF-IDF · AI Workflow Automation |
| **Machine Learning & Data Science** | scikit-learn · XGBoost · LightGBM · PyTorch · CNNs & Transfer Learning · Prophet · Pandas · NumPy · SciPy · imbalanced-learn · Classification · Regression · Time-Series Forecasting · Recommendation Systems (Collaborative Filtering, Matrix Factorization) · Churn & CLV Prediction · Customer Segmentation · K-Means Clustering · Gradient Boosting · Feature Engineering · Hyperparameter Optimisation · Imbalanced Data · Leakage Detection · Uplift Modelling & Causal Inference · Statistical Power Analysis · NLP & Sentiment Analysis · Computer Vision (YOLO Object Detection) · SARIMA · Explainable AI (SHAP/LIME) |
| **Model Evaluation** | ROC-AUC · PR-AUC · Precision/Recall/F1 · NDCG@K · Hit Rate · MAPE · MAE · RMSE · R² · Cross-Validation · Threshold Optimisation |
| **MLOps** | MLflow · Experiment Tracking · Model Registry & Versioning · Model Deployment · Model Monitoring · Drift Detection · Retraining Pipelines · Train/Serve Skew Prevention · Containerised Deployment (Docker) |
| **Model Serving & APIs** | FastAPI · Flask · Django · REST · Pydantic · SQLAlchemy · Background Workers (Celery) |
| **Automation & Integration** | **n8n** · AI Workflow Automation · Microsoft Graph · Freshdesk · Payment gateways · Pay@ & BillPay integrations · Webhooks · Third-party REST/SOAP integration · API Management |
| **Databases** | PostgreSQL · Supabase · MongoDB · Redis · Pinecone *(vector)* · pgvector · SQLite |
| **Cloud Platforms: AWS & Microsoft Azure** | **AWS:** EC2 · S3 · Lambda · RDS · IAM · CloudWatch · API Gateway · KMS · CloudFront · Elastic Beanstalk <br> **Microsoft Azure (equivalents):** Azure Virtual Machines · Azure Blob Storage · Azure Functions · Azure SQL Database · Azure Database for PostgreSQL · Microsoft Entra ID · Azure Role-Based Access Control (Azure RBAC) · Azure Monitor · Log Analytics · Azure API Management <br> **Cloud Concepts:** Virtual Servers · Object Storage · Serverless Computing · Managed Relational Databases · Identity & Access Management · Logging & Monitoring · API Management |
| **Additional Work Experience (Freelance)** | Java · Spring Boot · C# · ASP.NET Core · Go · PHP · DevOps |

**Secondary stack** — not my day-to-day focus, but I've built with these and am comfortable picking them up on a project:
Java · Spring Boot · C# · ASP.NET Core · Go · PHP · C++ · C · RabbitMQ · SignalR · Elasticsearch · Azure

***

## 🎓 Education

**Bachelor of Engineering (B.Eng.) in Computer Science**
*Wenzhou University, Zhejiang, China · Graduated June 2024 · Four-year undergraduate degree*

***

## 🎯 Currently

- 🚀 Running a **live agentic AI system in production** handling real enterprise traffic
- 🔬 Building out **production ML serving** with MLflow tracking and drift monitoring
- 💼 Open to **AI / LLM Engineering** · **Generative & Applied AI** · **ML Engineering** · **Data Science** · **Automation & Integration Engineering** — *remote, relocation, contract or full-time*

***

## 📫 Contact

**Email:** mahlatinibrian@gmail.com
**LinkedIn:** [brian-m-a87a3341a](https://www.linkedin.com/in/brian-m-a87a3341a)
