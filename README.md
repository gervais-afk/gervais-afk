<div align="center">

# KOA Marie Gervais Nelly

**AI Engineer & Data Architect** · RAG & GraphRAG · Agentic pipelines · AI for construction

*Civil engineer turned AI engineer: I build AI tools that domain experts can check, line by line.*

[Portfolio](https://portfolio-gervais.vercel.app/?lang=en) · [CV (PDF)](https://portfolio-gervais.vercel.app/KOA_MARIE_GERVAIS_NELLY_CV_EN.pdf) · [LinkedIn](https://www.linkedin.com/in/marie-gervais-koa) · [Email](mailto:magenel85@gmail.com)

[Dev.to](https://dev.to/gervais_marie) · [Devpost](https://devpost.com/magenel85) · [Google Developer Program](https://me.developers.google.com/u/113140160674270711299) · Douala / Ngaoundéré, Cameroon

</div>

---

### About me

- **Master's in Applied AI** at the University of Ngaoundéré (2025–2027, in progress), after a **BTS & Licence in Civil Engineering** (building).
- I build **document search (RAG, GraphRAG)**, **agent pipelines** and **data tooling**. My rule: show the source, or say "I don't know".
- **8 years in aviation security** (CCAA, shift lead): procedures, audits and incident reports. I bring the same discipline to software: tests, traceability, no silent guesses.
- **Now building:** [ArchiCam Studio](https://github.com/gervais-afk/plan-to-3d-house), which turns an architect's PDF plan into a 3D walkthrough, a cost estimate and client documents.
- **Open to** AI / data engineering roles and freelance missions, remote or in Cameroon.

---

### Flagship project: ArchiCam Studio, from 2D plan to 3D house

<table>
<tr>
<td width="43%" valign="middle"><img src="assets/archicam-plan.jpg" alt="Realistic 2D floor plan of a single-storey villa, rendered by ArchiCam Studio" width="100%"></td>
<td width="57%" valign="middle"><img src="assets/archicam-3d.webp" alt="Photorealistic animation of the same villa: arrival at the front porch, then the living room" width="100%"></td>
</tr>
</table>

**[plan-to-3d-house](https://github.com/gervais-afk/plan-to-3d-house)**: a web platform for architects in Cameroon.

- **Reads real CAD PDFs**: walls from the cut pen, doors from swing arcs, windows from glazing lines, and the scale **measured from the written dimensions** (it caught a title block saying 1/50 on a plan drawn at 1/80).
- **3D in the browser** (Three.js): the house rises as you scroll, with a guided tour, a free walk with stairs, and several floors, each with its own ceiling height.
- **Deliverables for the client**: cost estimate in FCFA, preliminary design file (APS), plan book, PDF exports, and AI photorealistic renders.
- **Never invents silently**: anything uncertain goes to a "to check" list, and the human validations stay human.
- **Engineering**: ~107 JS modules (~57k lines), **750+ automated tests** (`node:test`), no build step, no runtime framework.

`JavaScript` `Three.js` `Node.js` `pdf.js` `Gemini API` `Remotion`

---

### Other projects

<table>
<tr>
<td width="50%" valign="top">

<img src="assets/k1-mathinfo.jpg" alt="K1-MathInfo assistant" width="100%">

**K1-MathInfo**: academic research assistant (GraphRAG)<br>
Master's project for the Math & CS department, University of Ngaoundéré (team of two).

- 525 works (2010–2026) searchable with **hybrid search, references and abstention**
- Explainable recommendations (weighted Jaccard)
- Six-dimension **star-schema warehouse** for OLAP

`FastAPI` `Neo4j` `Redis` `LangGraph` `OLAP`<br>
[Live demo](https://k1.archicam-ai.com) · [Article](https://dev.to/gervais_marie/building-a-zero-hallucination-academic-graphrag-1379-nodes-multi-agent-orchestration-local-4mfo) · [Showcase](https://github.com/gervais-afk/k1-mathinfo-showcase) (code private, university)

</td>
<td width="50%" valign="top">

<img src="assets/dataset-automator.jpg" alt="Dataset Automator" width="100%">

**Dataset Automator**: MLOps notebook factory<br>
Solo prototype for the **Google Cloud #AllThingsAgentic Hackathon**.

- Profiles and cleans CSV files, then compares tabular models in a reproducible flow
- Applies business rules and tracks experiments
- Generates **documented, ready-to-run Jupyter notebooks**

`Python` `Gemini` `Genkit` `scikit-learn` `Streamlit`<br>
[Code](https://github.com/gervais-afk/notebooks-factory) · [Devpost](https://devpost.com/magenel85) · [Article](https://dev.to/gervais_marie/how-i-built-a-multi-agent-mlops-control-center-with-google-tabfm-gemma-2b-eu-ai-act-38c7)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="assets/vigiesahel.jpg" alt="VigieSahel dashboard" width="100%">

**VigieSahel**: climate, health and farming risk in the Sahel<br>
Predictive dashboard: crop yields, air quality (PM2.5) and epidemic alerts by region.

- Gradient boosting models (XGBoost, CatBoost) with tracked experiments
- Data-drift monitoring
- Real-time database (Supabase) behind the dashboard

`Python` `XGBoost` `CatBoost` `Supabase` `MLflow` `Streamlit`<br>
[Code](https://github.com/gervais-afk/VigieSahel)

</td>
<td width="50%" valign="top">

**Remotion Studio**: videos generated from code<br>
Product videos built straight from the 3D model (React + Three.js), with AI voices, subtitles and automatic loudness control (−14 LUFS). Delivered in horizontal and TikTok vertical formats.

`TypeScript` `React` `Remotion` `Three.js` `FFmpeg`<br>
[Code](https://github.com/gervais-afk/remotion-studio)

---

**Private code, public showcases** (demo on request)

- **[Archi Cam AI](https://github.com/gervais-afk/archi-cam-ai-showcase)**: BIM / IFC analysis and quantity takeoff for construction
- **[ASU Audit-Ready](https://github.com/gervais-afk/asu-audit-ready-showcase)**: compliance dashboard for airport security audits
- **[Sovereign BI](https://github.com/gervais-afk/sovereign-bi-showcase)**: questions in plain language over SQL and graph data, with guardrails

</td>
</tr>
</table>

---

### Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,threejs,nodejs,fastapi&perline=7" alt="Languages and frameworks"><br>
  <img src="https://skillicons.dev/icons?i=postgres,sqlite,redis,mongodb,pytorch,sklearn,docker&perline=7" alt="Data and ML"><br>
  <img src="https://skillicons.dev/icons?i=gcp,firebase,supabase,vercel,githubactions,git&perline=6" alt="Cloud and tooling">
</p>

<p align="center">Also: Neo4j / Cypher · pgvector · LangGraph · CrewAI · Genkit · MCP · MLflow · Optuna · Streamlit · Remotion</p>

---

### Writing & talks

- [Building a zero-hallucination academic GraphRAG](https://dev.to/gervais_marie/building-a-zero-hallucination-academic-graphrag-1379-nodes-multi-agent-orchestration-local-4mfo) (Dev.to)
- [How I built a multi-agent MLOps control center](https://dev.to/gervais_marie/how-i-built-a-multi-agent-mlops-control-center-with-google-tabfm-gemma-2b-eu-ai-act-38c7) (Dev.to)
- [Le Lab du Machine Learning](https://www.youtube.com/channel/UCghSe-2vRGK4NOM7LLPyOAw): ML tutorials in French (YouTube)
- Certificate of Excellence & Integrity, CCAA (2023)

---

<details>
<summary><b>Version française</b></summary>

<br>

**Ingénieur IA & Architecte Data.** Je conçois de la recherche documentaire (RAG, GraphRAG), des chaînes d'agents et des outils de données qu'un expert métier peut vérifier.

- Master professionnel en IA appliquée, Université de Ngaoundéré (2025–2027, en cours) ; BTS et Licence en génie civil (bâtiment).
- 8 ans en sûreté aéroportuaire (CCAA, chef de groupe) : procédures, audits, rapports d'incidents.
- Projet phare : **ArchiCam Studio**. Il lit un plan PDF d'architecte et en tire une visite 3D, une estimation en FCFA et les documents du client. Plus de 750 tests automatiques.
- Ouvert aux postes en IA et data, et aux missions en freelance (à distance ou au Cameroun).

[CV en français (PDF)](https://portfolio-gervais.vercel.app/KOA_MARIE_GERVAIS_NELLY_CV_FR.pdf) · [Portfolio](https://portfolio-gervais.vercel.app/)

</details>

<div align="center">

**Let's talk:** [magenel85@gmail.com](mailto:magenel85@gmail.com) · [LinkedIn](https://www.linkedin.com/in/marie-gervais-koa) · [Portfolio](https://portfolio-gervais.vercel.app/?lang=en)

</div>
