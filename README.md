<div align="center">

# Nicolas Santos

**Data Engineer · Analytics & Applied AI**

Data Engineering Intern @ MRV&CO &nbsp;·&nbsp; Computer Science @ UNIFOR &nbsp;·&nbsp; Fortaleza, Brazil

**I turn Brazilian public data into products people actually use** — interactive dashboards, data stories and AI agents, built end to end.

<a href="https://nicolassantos.vercel.app/">
  <img src="https://img.shields.io/badge/Portfolio-111827?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" />
</a>
<a href="https://www.linkedin.com/in/nicolas-santos-986861304/">
  <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:nicolasxavier445@gmail.com">
  <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://www.databricks.com/blog/welcoming-first-cohort-databricks-student-fellows">
  <img src="https://img.shields.io/badge/Databricks%20Student%20Fellow-FF3621?style=flat-square&logo=databricks&logoColor=white" alt="Databricks Student Fellow" />
</a>
<a href="https://www.linkedin.com/posts/nicolas-santos-986861304_googlestudentambassadors-ia-gemini-ugcPost-7492579801720078336-VESk/">
  <img src="https://img.shields.io/badge/Google%20Student%20Ambassador-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Student Ambassador" />
</a>

</div>

I build data and AI systems that run end to end — from messy public datasets to the interface someone actually opens. My work sits where **data engineering**, **data visualization** and **applied LLMs** meet: multi-source pipelines over census, security and transit data; scroll-driven data stories with 3D maps; and AI agents that act on their own but leave the real decisions to a human.

Every project starts from the same question: what does this data let someone decide that they couldn't before?

---

## Featured Work

### [Bairros de Fortaleza — Where to Live in Fortaleza](https://github.com/NicolasDev-web/Dashboard_de_Bairros_de_Fortaleza)

<a href="https://dashboardfortaleza.vercel.app">
  <img src="https://raw.githubusercontent.com/NicolasDev-web/Dashboard_de_Bairros_de_Fortaleza/main/dashboard/og.jpg" width="100%" alt="Bairros de Fortaleza: all 121 neighborhoods compared with open data" />
</a>

All **121 neighborhoods** of Fortaleza compared side by side — income, sanitation, safety, traffic, bus travel time and price per m² — plus a 9-question quiz that ranks the neighborhoods that fit your budget and priorities, and a 3D tour of each one with 30 low-poly landmark models.

Behind the map is a **17-step Python pipeline** that joins the 2010 and 2022 Censuses, state security records, traffic radar data, OpenStreetMap and transit GTFS feeds. Door-to-door bus times between every pair of neighborhoods are routed with **r5py**, the same engine IPEA uses in its *Access to Opportunities* project, and price per m² comes from listings I scrape and clean with my own tool, PriceRadar.

**[Live dashboard →](https://dashboardfortaleza.vercel.app)**

`Python` `Pandas` `GeoPandas` `r5py` `OpenStreetMap` `JavaScript` `Leaflet` `Three.js` `Vercel`

---

### [Agiliza AI — Autonomous Logistics Agent](https://github.com/NicolasDev-web/Agiliza-AI) &nbsp;<sub>· 🏆 Top 11 at GoHacks Talent</sub>

<img src="https://raw.githubusercontent.com/NicolasDev-web/Agiliza-AI/main/docs/midia/demo.gif" width="100%" alt="Agiliza AI demo: the agent working live next to the manager's decision queue" />

An AI teammate for e-commerce logistics. It reads five carrier portals in five different formats, measures on-time delivery by carrier and ZIP prefix, benchmarks against competitors and **proposes the shortest delivery promise the site can still keep**. Built for the *Transport Challenge* at GoHacks Talent — finished **in the top 11 of 26 finalists** selected from hundreds of applicants, in my first hackathon.

The interesting part is the autonomy boundary. The agent reroutes shipments and opens carrier incidents on its own, but any change to the delivery promise goes to a manager for approval — and that rule lives **in the server code, not in the prompt**. 18 tools, a background autopilot loop, live tool calls streamed over SSE, voice input, and manager decisions delivered to the analyst over WhatsApp.

`Python` `LLM tool calling` `SQLite` `Server-Sent Events` `JavaScript` `Leaflet` `Node.js`

---

### [Pix no Ceará — Scrollytelling Data Story](https://github.com/NicolasDev-web/Pix_ceara)

<a href="https://nicolasdev-web.github.io/Pix_ceara/">
  <img src="https://raw.githubusercontent.com/NicolasDev-web/Pix_ceara/main/site/video/poster.jpg" width="100%" alt="Pix no Ceará: Fortaleza has 28% of residents and receives 49% of all Pix" />
</a>

An animated data story on how the **184 municipalities of Ceará** use Pix, Brazil's instant-payment system — now **R$ 75 billion a month**, 26× more than in 2020. The headline finding: *the money concentrates in one place, the habit doesn't.* Fortaleza holds 28% of residents but receives 49% of the money, while in 176 of 184 cities most residents already pay by Pix every month.

A 3D column map where height always means a number, D3 charts that react to scroll, and a city search with shareable links. Every figure in the text is computed from Central Bank and IBGE open data — none is typed by hand. Accessible by design: respects reduced motion, works by keyboard, and falls back to a flat SVG map without WebGL.

**[Read the story →](https://nicolasdev-web.github.io/Pix_ceara/)** &nbsp;·&nbsp; **[Watch the 24s teaser →](https://nicolasdev-web.github.io/Pix_ceara/video/)**

`JavaScript` `D3.js` `Three.js` `Python` `Open data (BCB · IBGE)` `GitHub Pages`

---

### [Text-to-PySUS — Conversational Analyzer](https://github.com/NicolasDev-web/Text-to-PySUSConversationalAnalyzer)

A conversational data analyst for Brazil's Mortality Information System (SIM/DATASUS). You ask a demographic or epidemiological question in plain language; the system generates Python, executes it inside an **isolated Docker sandbox**, and returns charts with an executive summary.

The hard parts weren't the LLM — they were the data engineering around it: autonomously downloading, caching and filtering DATASUS parquet files, translating cryptic CID-10 codes into readable diagnoses, and choosing a chart type that doesn't collapse under a long tail of categories.

`Python` `Qwen2.5-Coder` `PySUS` `Docker` `Plotly`

---

### [P.U.L.S.E. — Local RAG for Public Health](https://github.com/NicolasDev-web/P.U.L.S.E)

*Pipeline Unique for Reading and Epidemiological Segmentation.*

Clinical guidelines run to hundreds of pages, and healthcare data can't be shipped to a third-party API. P.U.L.S.E. is a fully local RAG system that ingests clinical PDFs and CSVs and answers questions against them — **no data leaves the machine, LGPD-compliant by construction, zero inference cost**.

Built on a Medallion-style architecture adapted for AI workflows: Bronze ingestion → Silver chunking and cleaning → Gold embedding and vector persistence → RAG retrieval.

`Python` `LangChain` `ChromaDB` `Ollama (Phi-3)` `Pandas` `Streamlit`

---

## More Live Projects

| Project | What it is | Try it |
|:--|:--|:--:|
| [Rastro](https://github.com/NicolasDev-web/Rastro) | Independent investigation tracing federal parliamentary amendments sent to Ceará — CGU, IBGE and Congress open data, Python pipelines and a Next.js site | [**Open →**](https://rastro-ruby.vercel.app) |
| [Fôlego](https://github.com/NicolasDev-web/Folego) | Data story on credit, loan arrears, formal jobs and income across Ceará's 184 municipalities — BCB, IBGE and Novo Caged | [**Open →**](https://folego-vert.vercel.app/) |
| [Pergunte à Reforma](https://github.com/NicolasDev-web/pergunte-a-reforma) | AI agent for Brazil's tax reform: computes CBS/IBS/IS with the Receita Federal's official engine and cites LC 214/2025 — MCP connector for Claude, ChatGPT and Gemini | [**Open →**](https://pergunte-a-reforma.vercel.app) |
| [Fortaleza de Bike](https://github.com/NicolasDev-web/fortaleza-de-bike) | Interactive map of Fortaleza's cycling network plus a 3D bike race along Beira-Mar — Leaflet and Three.js on city open data | [**Open →**](https://fortaleza-de-bike.vercel.app) |
| [Operação Portal](https://github.com/NicolasDev-web/operacao-portal) | Turn-based educational battle game about functions (injective, surjective, bijective) for Discrete Math at UNIFOR — Canvas 2D and Web Audio | [**Play →**](https://operacao-portal.vercel.app) |
| [Portfolio](https://github.com/NicolasDev-web/Portfolio) | My data & BI portfolio — TypeScript, React and Vite | [**Open →**](https://nicolassantos.vercel.app/) |

---

<details>
<summary><b>More projects</b></summary>

<br />

| Project | What it is |
|:--|:--|
| [Agente TCE](https://github.com/NicolasDev-web/Agente_TCE) | LangGraph agent for semantic and SQL search over public contracts, with PostgreSQL + pgvector hybrid retrieval and Langfuse tracing · in development |
| [NoteAI](https://github.com/NicolasDev-web/NoteAI) | Local-first desktop notes app with on-device LLM inference — Rust, Tauri 2 and llama.cpp |
| [Student AI-Impact Warehouse](https://github.com/NicolasDev-web/dw-impacto-ia-estudantes) | Star-schema design for an analytics warehouse — declared grain, junk dimension, open modelling trade-offs. Design doc; SQL not yet implemented |
| [Titanic Survival Simulator](https://github.com/NicolasDev-web/titanic-simulador) | pandas ETL and a scikit-learn Random Forest exported to JavaScript, running in the browser with a collision animation |
| [Churn Prediction](https://github.com/NicolasDev-web/ChurnPrediction) | End-to-end customer churn modelling in a Jupyter workflow |
| [Facebook Ego Networks](https://github.com/NicolasDev-web/TrabalhoGrafosFacebook) | Structural analysis of scale-free behaviour in social graphs |
| [Dijkstra](https://github.com/NicolasDev-web/-AlgoritmoDeDijkstra) · [MST](https://github.com/NicolasDev-web/ArvoreGeradoraMinima) · [Graph Coloring](https://github.com/NicolasDev-web/ProblemadeColoracaoemGrafos) | Graph algorithm implementations in Python and Java |
| [OS Process Scheduler Simulator](https://github.com/NicolasDev-web/Simulador-de-Processos-e-Escalonamento---SO) | Process scheduling simulator built from scratch in Java |

</details>

---

## Recognition

**[Databricks Student Fellows](https://www.databricks.com/blog/welcoming-first-cohort-databricks-student-fellows)** — one of five fellows highlighted from the program's inaugural cohort.

**[GoHacks Talent — Top 11](https://github.com/NicolasDev-web/Agiliza-AI)** — [Agiliza AI](https://github.com/NicolasDev-web/Agiliza-AI) finished among the top 11 of 26 finalists, selected from hundreds of applicants.

**[Google Student Ambassador](https://www.linkedin.com/posts/nicolas-santos-986861304_googlestudentambassadors-ia-gemini-ugcPost-7492579801720078336-VESk/)** — selected for the 2026 Brazilian cohort, representing Google on campus and working with the Gemini ecosystem.

<div align="center">

<table>
<tr>
<td align="center"><img src="assets/databricks-student-fellows-cohort.png" height="220" alt="The five featured Databricks Student Fellows" /></td>
<td align="center"><img src="assets/google-student-ambassador.png" height="220" alt="Nicolas Santos as a Google Student Ambassador, 2026 Brazilian cohort" /></td>
</tr>
<tr>
<td align="center"><sub>The five featured Databricks Student Fellows.</sub></td>
<td align="center"><sub>Google Student Ambassador — 2026 Brazilian cohort.</sub></td>
</tr>
</table>

</div>

---

## Stack

**Languages** &nbsp; Python · TypeScript · JavaScript · SQL · Rust · Java · R

**Data & Analytics** &nbsp; Pandas · NumPy · GeoPandas · Power BI · Dimensional modelling · Jupyter

**Visualization** &nbsp; D3.js · Three.js · Leaflet · Plotly · Scrollytelling

**AI & LLM** &nbsp; LangChain · LangGraph · ChromaDB · pgvector · Ollama · llama.cpp · Langfuse · Streamlit

**Platform** &nbsp; Docker · PostgreSQL · SQLite · Git · Tauri · React

---

<div align="center">

Building data and AI products on Brazilian public data — open to internships, collaborations and conversations about either.

[**Portfolio**](https://nicolassantos.vercel.app/) &nbsp;·&nbsp; [**LinkedIn**](https://www.linkedin.com/in/nicolas-santos-986861304/) &nbsp;·&nbsp; [**Email**](mailto:nicolasxavier445@gmail.com)

</div>
