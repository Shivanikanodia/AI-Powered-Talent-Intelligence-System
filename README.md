# 🧠 AI-Powered Talent Intelligence System

Designed and deployed an explainable, lakehouse-backed semantic AI resume search and talent analytics platform that replaces manual Boolean queries with natural language retrieval while reducing keyword and title bias. Automated end-to-end 6 steps workflows—including candidate discovery, filtering, skill-evidence extraction, side-by-side comparison, compensation benchmarking, and hiring-partner briefs with 3 steps search and synthesis. 

• Efficiency: Cut manual screening and sourcing cycles through semantic ranking and automated summary generation.
• Quality & Fairness: Reduced keyword and title-matching bias to surface qualified, diverse candidates on page 1.
• Retention Signals: Linked early recruiting indicators to downstream attrition risk to flag stability trade-offs earlier.
• Decision Intelligence: Delivered near-real-time pay-band and retention guidance to hiring managers to strengthen offers and workforce stability.

---

## 🚀 Business Problem

Traditional Applicant Tracking Systems (ATS) often:

- Rely heavily on keyword matching and missing semantic relevance.
- Lack transparency in candidate ranking and why someone sits at position 1
- Require manual resume screening, search string crafting and increase in recruiter effort.
- Inconsistent alignment between hiring managers expectations and roles.
- Provide limited support for talent analytics and decision insights.

---

## 💡 Solution Overview

This system converts unstructured resumes into structured, queryable data and applies hybrid retrieval + re-ranking to identify the most relevant profiles in position first, second and third. 
The solution combines semantic search, structured feature scoring, cross-encoder re-ranking, evidence grounded LLM summaries and self-service insights to help recruiters evaluate candidates transparently and much faster.

---

## 🔑 Key Capabilities

- 📄 Resume parsing using Databricks AI functions: `ai_parse_document` and `ai_extract`
- 🧮 Feature based fairness scoring for skills match, experience fit, domain alignment, pay competitiveness and long term retention. 
- 🔍 Semantic search using Sentence BERT embeddings and FAISS VectorDB
- 🧠 Cross-encoder re-ranking for improved precision and contextual relevance
- ✨ LLM generated summaries grounded in resume data 
- 💬 Natural language querying for recruiter friendly interaction using databricksapps and Genie
- 📊 Explainable ranking outputs with optmimal alignment, strengths, gaps and next steps. 

---

## 💼 Business Impact

- ⏱️ Reduces resume screening time by 3x via automated insights.
- 🎯 Improves talent discovery through context aware matching.
- 🤝 Enhances recruiter trust with explainable evidences, compensation insights and career progression outputs.

---

## 🧠 System Architecture: High-Level

The system follows a hybrid architecture combining structured feature scoring, semantic search, and LLM-powered insights:

```
┌─────────────────┐
│  PDF Resumes    │
└────────┬────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Phase 1: Ingestion & Parsing           │
│  • ai_parse_document()                  │
│  • ai_extract() with schema             │
│  • Bronze → Silver normalization        │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Phase 2: Feature Engineering           │
│  • Skills matching                      │
│  • Experience alignment                 │
│  • Seniority/location fit               │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Phase 3: Semantic Search & Re-Ranking  │
│  • BERT embeddings → FAISS index        │
│  • Cross-encoder re-ranking             │
│  • Hybrid score (features + semantic)   │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Phase 4: Evidence & Explainability     │
│  • Resume evidence extraction           │
│  • LLM recruiter summaries              │
│  • Career trajectory analysis           │
└────────┬────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────┐
│  Streamlit UI + Genie Interface         │
│  • Ranked candidates                    │
│  • Screening questions                  │
└─────────────────────────────────────────┘

---

## 📚 Module Reference

Quick reference for key files and their purpose:

| File/Module | Purpose | Key Functions |
|-------------|---------|---------------|
| **app.py** | Streamlit app entry point | Main UI rendering, user interactions |
| **src/config.py** | Configuration management | Environment variables, table paths, job IDs |
| **src/data_loader.py** | Data loading from Unity Catalog | `load_recruiter_ui()`, `load_resume_experience()` |
| **src/evidence.py** | Resume evidence extraction | `extract_evidence()`, `validate_claims()` |
| **src/recommendation.py** | LLM recommendation engine | `generate_recommendation()`, `suggest_screening_questions()` |
| **src/scoring_pipeline.py** | Pipeline integration | `trigger_scoring_pipeline()`, `get_scored_candidates()` |
| **src/ui_components.py** | Reusable Streamlit components | `render_candidate()`, `render_scorecard_table()` |
| **scripts/trigger_pipeline.py** | Manual pipeline triggering | Pipeline execution, monitoring |
| **notebooks/** | Data pipeline notebooks | Feature engineering, embeddings, evaluation |
| **config/env.example.py** | Environment variable template | Setup guide for secrets |

> **Full structure documentation**: See [docs/FILE_STRUCTURE.md](docs/FILE_STRUCTURE.md) for comprehensive file explanations.

---

# Dataset

Over 2,000 resumes collected from Kaggle, LinkedIn, and X-Ray Search.

Roles included:
Data Scientist
Data Analyst
Software Engineer

Profiles across multiple experience levels and countries including the USA, UK, Australia, and India
Resume formats included highly unstructured layouts with tables, columns, and varying section structures

--- 

# 🔍 Data Pipeline

## Phase 1: System Architecture and Data Modeling

The data pipeline follows a Medallion Architecture consisting of:

Raw Layer- Stores parsed resume documents extracted from PDFs using AI_PARSE_DOCUMENT
Processed Layer - Performs schema extraction, text normalization and cleaning, data standardisation, abbreviation handling, and ontology mapping. 
Gold Layer- Stores analytics ready candidate entities and semantic matching outputs. 

This layered architecture improves scalability, lineage, auditing, and maintainability of the pipeline.

Dimensional Data Modeling:

A candidate-centric dimensional model was designed using structured entities such as:

Candidate Profile, Resume Master, Skills, Education, Experience, Embeddings and Cross Encoder Scores

## Phase 2: Resume Processing & Structuring

Transforms unstructured PDFs into queryable structured data:

1. **Ingestion**: Read PDFs from Unity Catalog Volume
2. **Parsing**: `ai_parse_document()` extracts layout-preserving elements (text, tables, metadata)
3. **Structured Extraction**: `ai_extract()` with schema generates:
   - `resume_core` (name, email, location)
   - `resume_skills`
   - `resume_experience`
   - `resume_education`
4. **Normalization**: Standardize skills (`ML` → `Machine Learning`), handle synonyms, clean formatting

<img width="729" height="195" alt="Screenshot 2026-04-27 at 19 07 41" src="https://github.com/user-attachments/assets/ca868aa9-845f-4b5b-aaa3-b390387b11a2" />

---

## Phase 2: Feature Scoring

The system computes lightweight structured features with fairness gaurdials to measure candidate against a recruiter query.

Feature scores include:

- Experience alignment
- Skills match
- Seniority fit
- Education alignment
- Location match

---

## Phase 3: Embeddings, Retrieval & Re-Ranking

### Resume Chunking

Resume content is chunked into searchable sections.

For approximately 500 resumes:

- Around 15,000 raw chunks were generated
- Around 3,400 cleaned chunks were retained after preprocessing

### Semantic Search

The system uses section-level embeddings with Sentence BERT.

The workflow includes:

1. Generate embeddings for resume sections
2. Store embeddings in a FAISS index
3. Convert recruiter query into an embedding
4. Retrieve top-N relevant resume sections
5. Aggregate section level results into resume level relevance and generates job_relevance_score

### Cross-Encoder Re-Ranking

A cross-encoder evaluates the recruiter query and resume section jointly on TOP 100 Chunks for semantic matching step.
This improves contextual understanding and ranking precision compared with embedding similarity alone and returns fina_rerank_score.

### Hybrid Ranking

The final ranking combines:

- Structured feature score
- Semantic - job_relevance_score
- Cross-encoder - final_rerank_score

This hybrid approach balances explainability, precision, and semantic relevance.

<img width="512" height="132" alt="Screenshot 2026-05-09 at 23 36 44" src="https://github.com/user-attachments/assets/08bfd310-41f7-4dfe-91a3-f58f7f0a6bdd" />

---

# 📊 Candidate Summary & Explainability Layer

The system leverages the Genie interaction layer for resumes saved in Delta tables and use LLM model with controlled prompt engineering to generate concise, evidence based candidate summaries and recruiter recommendations for frond end streamlit app.

The LLM is used only after scoring and evidence extraction. It does not decide the score. The summaries are strictly grounded in retrieved resume sections, ensuring high factual accuracy and minimizing hallucinations.

---

## Explainable Ranking Outputs

Candidate ranking is decomposed into interpretable components such as:

- Must-have skill coverage
- Experience fitment
- Location match
- Education relevance
- Career trajectory signals

This allows to clearly understand why a candidate is ranked higher or lower.

---

## Resume Evidence

Evidence of skills and experience is generated using only the most relevant retrieved resume segments through semantic search and cross-encoder re-ranking at fingerprint. Every statement is traceable to source data.
Evidence is backed by explicit references to resume sections such as:

- Experience
- Skills
- Projects
- Education
- Certifications

This improves transparency, reduce time in evaluating 1000+ resumes and trust in the recommendation.

---

## Hiring Signals & Career Trajectory

The system calculates stability metrics from work history (not LLM-generated): average tenure, job transitions, and stability indicators. These metrics help cross functional team predict retention and assess long-term reliability.

---

## Recruiter Summaries:

- Optimal alignment
- Career Trajectory and Skills evidences
- compensation insights matched for geography, industry and Job level
-  Highlights gaps and next steps

Instead of keyword filtering, this system enables transparent and evidence based talent planning.

---

# 📊 Evaluation Metrics

The system is evaluated using matching quality, latency, and factual consistency metrics.

## Metrics Used

- 🎯 Precision@K
- 📈 NDCG@K
- 🥇 MRR@K
- 🔁 Consistency checks
- ⚠️ Hallucination checks

---

## Benchmarking Setup

Five benchmarking label queries were created to evaluate model performance based on relevance.

Example ground truth labels:

```python
ground_truth_df = pd.DataFrame([
    {"query_id": "q1", "resume_id": "44", "relevance": 2},
    {"query_id": "q1", "resume_id": "52", "relevance": 2},
    {"query_id": "q1", "resume_id": "49", "relevance": 1},
    {"query_id": "q1", "resume_id": "61", "relevance": 1},
    {"query_id": "q1", "resume_id": "68", "relevance": 1},
    {"query_id": "q1", "resume_id": "57", "relevance": 0},
])
```

---

## Scoring Approaches Compared

The following ranking approaches were benchmarked:

1. **RAG-only**
   - Uses semantic similarity from embeddings

2. **Cross-encoder**
   - Re-ranks candidates using joint query-resume evaluation

3. **Hybrid model** ✅
   - Combines feature scoring, cross-encoder ranking, and RAG-based retrieval

---

## Evaluation Results Summary:


<img width="478" height="378" alt="Screenshot 2026-04-27 at 19 11 50" src="https://github.com/user-attachments/assets/517cf875-1622-4416-a2ec-7e2ffae1d89f" />

The cross-encoder achieved the strongest ranking quality, with the highest Precision and MRR values.

MRR (Mean Reciprocal Rank) measures where the first relevant candidate shows up in the results—it scores 1.0 for #1, 0.5 for #2, and 0.33 for #3. A 0.98 MRR means that across almost every search query, the very first profile on the recruiter's screen is already a strong match, so they don't have to waste time scrolling or doing manual filtering.

0.90 Precision guarantees the rest of the shortlist holds up—meaning 9 out of every 10 surfaced candidates are genuinely relevant, so recruiters aren't wading through false positives just to find the next good hire


---

# 📁 Project Structure

```text
AI-Powered-Talent-Intelligence-System/
├── README.md                  # Project overview & quick start
├── app.py                     # Streamlit app entry point
├── app.yaml                   # Databricks App deployment config
├── requirements.txt           # Python dependencies
├── .gitignore                 # Git exclusion rules
│
├── src/                       # Core application modules
│   ├── config.py              # Configuration & environment management
│   ├── data_loader.py         # Data loading from Unity Catalog
│   ├── evidence.py            # Resume evidence extraction
│   ├── recommendation.py      # LLM recommendation engine
│   ├── scoring_pipeline.py    # Pipeline integration
│   └── ui_components.py       # Streamlit UI components
│
├── notebooks/                 # Data pipeline notebooks
│   ├── 02_feature_engineering.py
│   └── 03_embeddings_and_reranking.py
│
├── config/                    # Configuration templates
│   └── env.example.py         # Environment variable template
│
├── scripts/                   # Utility scripts
│   └── trigger_pipeline.py    # Manual pipeline trigger
│
└── docs/                      # Documentation
    ├── FILE_STRUCTURE.md      # Complete file explanations
    └── ARCHITECTURE.md        # (Coming soon) System architecture
```

> **See [docs/FILE_STRUCTURE.md](docs/FILE_STRUCTURE.md) for detailed explanations of each file and directory.**

---

# 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/Shivanikanodia/AI-Powered-Talent-Intelligence-System.git

# Navigate to project directory
cd AI-Powered-Talent-Intelligence-System

# Install dependencies
pip install -r requirements.txt

# Set up environment variables
cp config/env.example.py .env
# Edit .env and add your Databricks credentials

# Run the Streamlit app locally
streamlit run app.py
```

**For AI recommendation engine:**
```bash
ollama run llama3
```

---

# 🛠️ Tech Stack

- Python 3.10
- FAISS
- Sentence-Transformers
- Cross-Encoder MiniLM
- Databricks
- Delta Lake
- Databricks AI Functions
- SQL
- Semantic Data Models
- Streamlit
- Pandas
- NumPy

# 🔮 Future Work

- MLflow-based evaluation and experiment tracking
- Responsible AI safeguards
- Prompt injection handling
- Expanded benchmarking dataset
- Improved skill ontology and taxonomy mapping

---

# 📜 License

This project is intended for educational and internal enterprise use.

---

# 🙋‍♀️ Author

**Shivani Kanodia**

Master's in Business Analytics  
AI, Analytics, and Talent Intelligence Enthusiast
