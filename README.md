
<div align="center">

# Hey, I'm Vidhya 👋

[![Typing SVG](https://readme-typing-svg.demolab.com/?lines=AI+%2F+ML+Engineer;Python+%7C+LLM+agents+%7C+RAG+%7C+NLP;B.Tech+CSE+(AI)+%40+KL+University%2C+2026&font=Fira+Code&center=true&width=580&height=55&color=7C3AED&vCenter=true&size=18&pause=1200)](https://github.com/VidhyaMadineni)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vidhya-madineni/)
[![Email](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vidhyamadinenis@gmail.com)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://huggingface.co/Vidhyamadineni)
[![Location](https://img.shields.io/badge/India-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)](#)

</div>

---

## Who am I?

I'm an AI / ML engineer and data analyst who likes turning messy data and vague questions into things that actually work, and measuring whether they do.

- 🎓 B.Tech in Computer Science & Engineering (AI and Process Automation), **KL University, Vijayawada**, 2022-2026, CGPA 9.24
- 🤖 Building with **LLM agents, RAG and NLP**: every project has an evaluation set, tests and a live demo
- 🛠️ Comfortable across the stack: Python models, FastAPI and Streamlit apps, SQL / NoSQL databases, Docker, CI
- 🧑‍🏫 Led 6+ hands-on workshops on Machine Learning and Data Science for 100+ students as Technical Director of my university's Data Science Club across 3 academic years
- 📫 Reach me on [LinkedIn](https://www.linkedin.com/in/vidhya-madineni/) or by [email](mailto:vidhyamadinenis@gmail.com)
- 💼 Open to **AI/ML Engineer · Data Science · Data Analyst · Software Development** roles
- 📍 India · Open to relocate

---

## Experience

### 💼 ML Intern · Cloud Orbit Technologies, Bengaluru
*Jul 2026 to present*

Team project: a privacy-preserving annotation system that finds faces, number plates and personal text in images, masks them, and sends low-confidence cases to human review before delivery.

- Designed the pipeline architecture: detect → mask → confidence check → human review → delivery
- Built the delivery layer: return the masked image, or send it to **CVAT**, **Label Studio** or **Xtreme1**, plus a custom annotator API with chained requests
- Wrote the **Dockerfile and docker-compose** setup and organised the project structure

`Python` `FastAPI` `Docker` `CVAT` `Label Studio`

🔗 [Team project repo](https://github.com/snehaja05d/privacy-preserving-annotation)

---

## Things I've built

### 📊 AI Data Analyst Agent

Ask business questions in plain English and get answers backed by SQL. A LangGraph agent writes the query, a guardrail checks it is read-only, DuckDB runs it on a retail warehouse (1.07M transactions, star schema, 9 data-quality checks), and the agent explains the numbers. Also a Streamlit dashboard, an 8-week sales forecast chosen by backtest, statistics, and an MCP server. 28 golden questions, 45 tests, CI.

`Python` `LangGraph` `Gemini` `DuckDB` `SQL` `Streamlit` `MCP`

🔗 [Code](https://github.com/VidhyaMadineni/ai-data-analyst-agent) · [Live demo](https://vidhya-ai-data-analyst.streamlit.app/)

---

### 📄 RAG Document Assistant

Ask questions about Indian financial and legal documents (RBI, SEBI, the DPDP Act, 366 pages) and get answers that cite the page. Hybrid search (dense + BM25, then a cross-encoder rerank), Gemini answers only from the retrieved passages and refuses questions the documents don't cover. 30-question evaluation set, 62 tests, FastAPI + Streamlit, Docker, CI.

`Python` `RAG` `Chroma` `fastembed` `Gemini` `FastAPI` `Streamlit` `Docker`

🔗 [Code](https://github.com/VidhyaMadineni/rag-document-assistant) · [Live demo](https://vidhya-rag-document-assistant.streamlit.app/)

---

### ⚖️ Legal Citation Classifier

When an Australian court judgment cites an earlier case, how does it treat it: cited, applied, followed, distinguished? 24,800 passages, 10 unbalanced classes, a leak-free grouped split, and a ladder of models from TF-IDF to fine-tuned Legal-BERT and ModernBERT (GPU). Averaging ModernBERT with a TF-IDF model scored best (0.395 macro-F1), checked with a bootstrap. The demo runs the model on ONNX Runtime.

`Python` `PyTorch` `Transformers` `scikit-learn` `ONNX` `MLflow`

🔗 [Code](https://github.com/VidhyaMadineni/legal-text-classifier) · [Model](https://huggingface.co/Vidhyamadineni/legal-citation-classifier) · [Live demo](https://vidhya-legal-citation-classifier.streamlit.app/)

---

### 📜 Skill Certification Tracker (Full-Stack)

A web app to manage professional certifications: uploads, expiry tracking, renewals and admin approvals. A **Spring Boot + Hibernate + MySQL** backend with the core APIs, and a multi-page web frontend for users and admins.

`Java` `Spring Boot` `Hibernate` `MySQL` `HTML`

🔗 [Backend](https://github.com/VidhyaMadineni/JFSD-SCT-BACKEND) · [Frontend](https://github.com/VidhyaMadineni/SKILL-CERTIFICATION-TRACKER)

---

## Certifications

| Certification | Date |
|---|---|
| Oracle Cloud Infrastructure 2025 Certified Foundations Associate | ✅ Dec 2025 |
| GitHub Foundations | ✅ May 2025 |
| Automation Anywhere Certified Essentials RPA Professional | ✅ May 2025 |
| Salesforce Certified AI Associate | ✅ Oct 2024 |
| Red Hat Certified Enterprise Application Developer | ✅ Sep 2024 |
| Aviatrix Certified Engineer, Multicloud Network Associate | ✅ Aug 2024 |
| Oracle Cloud Infrastructure 2024 Generative AI Certified Professional | ✅ 2024 |

---

## What I work with

<div align="center">

**Languages & AI/ML**

[![Skills](https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,fastapi,docker,githubactions,mysql,mongodb,js,git,github&perline=6&theme=dark)](https://skillicons.dev)

**Data & ML Toolkit**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangChain](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

</div>

---

## GitHub Stats

<div align="center">

![Vidhya's GitHub stats](https://github-readme-stats.vercel.app/api?username=VidhyaMadineni&show_icons=true&theme=tokyonight&hide_border=true&count_private=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=VidhyaMadineni&layout=compact&theme=tokyonight&hide_border=true)

![GitHub Streak](https://streak-stats.demolab.com?user=VidhyaMadineni&theme=tokyonight&hide_border=true)

</div>

---

<div align="center">

*Open to AI/ML Engineer · Data Science · Data Analyst · Software Development roles*

</div>

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,100:0D1117&height=100&section=footer)
