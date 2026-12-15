<div align="center">

# Prince Kumar

### AI & ML Engineering · LLM Systems · Software Engineering

**Third-year B.Tech in Artificial Intelligence & Data Science**  
Indian Institute of Technology Patna · 2024–2028

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/prince-kumar-iitp) [![Email](https://img.shields.io/badge/Email-Contact-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:princevippassana@gmail.com) [![Repositories](https://img.shields.io/badge/GitHub-Explore%20my%20work-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/princeshs?tab=repositories)

</div>

---

I’m interested in building intelligent software and understanding the systems that make it work — from retrieval and model evaluation to efficient inference and backend engineering. I enjoy turning research papers and technical ideas into working implementations, then measuring what actually improves.

## Currently building

### [SwiftLLM](https://github.com/princeshs/SwiftLLM) · LLM inference engine

> **In development** — A resource-efficient inference and benchmarking project to understand how autoregressive Transformer inference works and how caching changes its computational and memory costs.

My current learning path: byte-level tokenization, next-token prediction, Transformer implementation in PyTorch, and then a comparison of inference with and without a KV cache. The target is to measure latency, throughput, and memory usage on accessible hardware rather than assume that an optimization works.

`PyTorch` · `Transformers` · `KV caching` · `Performance benchmarking`

## Selected work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/princeshs/ResearchPilot">ResearchPilot</a></h3>
      <p><b>Agentic AI · Information Retrieval</b></p>
      <p>An evidence-grounded scientific research assistant with a four-node LangGraph workflow, hybrid dense/BM25 retrieval, cross-encoder reranking, Neo4j GraphRAG, and claim-level citation verification.</p>
      <p><b>61</b> papers · <b>5,495</b> indexed chunks<br/><b>0.922</b> verifier Macro-F1 on 100 claim–evidence pairs</p>
      <p><code>LangGraph</code> <code>Qdrant</code> <code>Neo4j</code> <code>FastAPI</code> <code>React</code></p>
      <p><a href="https://github.com/princeshs/ResearchPilot/blob/main/docs/FINAL_REPORT.md">Final report</a> · <a href="https://github.com/princeshs/ResearchPilot/blob/main/experiments/results/controlled_flash_lite/e1_e5_benchmark.md">Benchmark</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/princeshs/WD-GPR-SR-Battery-SOH">WD-GPR-SR</a></h3>
      <p><b>Applied ML · Uncertainty Quantification</b></p>
      <p>Battery state-of-health prediction with a wide-and-deep sparse variational Gaussian process, 64 inducing points, and selectively gated uncertainty-weighted symbolic residual correction.</p>
      <p><b>40</b> cells · <b>7,817</b> clean cycles<br/><b>4.59% → 4.39%</b> CALCE RMSE after residual correction</p>
      <p><code>PyTorch</code> <code>GPyTorch</code> <code>Symbolic regression</code> <code>LOCO-CV</code></p>
      <p><a href="https://github.com/princeshs/WD-GPR-SR-Battery-SOH/blob/main/2401AI38_MLProject.ipynb">Notebook</a> · <a href="https://drive.google.com/file/d/1lOkQKu9spHlPYYTAfS8v5HF0fzgnKlgz/view?usp=drive_link">Report</a> · <a href="https://drive.google.com/file/d/1FL6QtrUMaV6bsd1N0kYHoHCqg-oWbylW/view?usp=sharing">Poster</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/princeshs/tv_shows_recommendation_system">VistaVibe</a></h3>
      <p><b>Recommender Systems · Full Stack</b></p>
      <p>A personalized movie and TV discovery platform for <b>29,885 titles</b>, combining TF-IDF content similarity and ALS collaborative filtering with user taste profiles, cold-start onboarding, recommendation explanations, and LRU caching.</p>
      <p><code>FastAPI</code> <code>React</code> <code>scikit-learn</code> <code>SQLite</code> <code>TMDB API</code></p>
      <p><a href="https://tv-shows-recommendation-system.vercel.app/">Live demo</a> · <a href="https://github.com/princeshs/tv_shows_recommendation_system/blob/main/ARCHITECTURE.md">Architecture</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/princeshs/CampusKart">CampusKart</a></h3>
      <p><b>Backend Engineering · Real-Time Systems</b></p>
      <p>A campus-restricted marketplace with student email verification, JWT-based authentication, live time-limited auctions, product moderation, and a Socket.IO messaging prototype.</p>
      <p><code>React</code> <code>Node.js</code> <code>Express</code> <code>MongoDB</code> <code>Socket.IO</code></p>
      <p><a href="https://github.com/princeshs/CampusKart">Source code</a></p>
    </td>
  </tr>
</table>

<details>
<summary><b>Evaluation notes &amp; trade-offs</b></summary>

- **ResearchPilot:** Five retrieval/workflow ablations were evaluated over 30 held-out questions per arm. The verifier achieved 0.922 Macro-F1 (95% CI: 0.863–0.962). Not every retrieval or citation-improvement target was met; the full benchmark documents both successes and failures.
- **Battery SOH:** Evaluated across NASA and CALCE datasets using cell-held-out validation and three seeds. The pooled wide-and-deep GP achieved 9.48% RMSE with 96.6% coverage of its 95% prediction intervals. For CALCE, selective symbolic residual correction improved the base model's RMSE to 4.39% with 97.3% coverage; several point-prediction baselines achieved lower RMSE.

</details>

## Toolkit

| | Technologies |
| :--- | :--- |
| **Languages** | `Python` `C++` `C` `JavaScript` `TypeScript` `SQL` |
| **ML & deep learning** | `PyTorch` `GPyTorch` `scikit-learn` `XGBoost` `NumPy` `Pandas` `SHAP` `LIME` |
| **LLM & retrieval systems** | `LangGraph` `Hybrid RAG` `GraphRAG` `Qdrant` `Neo4j` |
| **Backend & web** | `FastAPI` `React` `Node.js` `Express` `Socket.IO` `Streamlit` `REST APIs` |
| **Data & development** | `MongoDB` `MySQL` `SQLite` `Git` `GitHub` `Linux` |

**Currently studying:** Transformer internals, deep learning, information retrieval, and efficient LLM inference.  
**Core foundations:** Data structures & algorithms, machine learning, NLP, operating systems, computer networks, databases, probability, and linear algebra.

## Beyond the code

- **Bihar Mathematics Olympiad 2021:** State Rank 1
- **IOQJS 2021:** Qualified; among the top 10% in Bihar
- **INMO 2020:** Participated
- **Certifications:** Machine Learning Specialization (Stanford Online / DeepLearning.AI); Deep Learning (DeepLearning.AI)
- **IIT Patna:** Former MPR Manager, E-Cell (E-Summit 2026); former Syahi core member and NSS volunteer; Inter-IIT Cultural Meet 7.0 logistics and hospitality team (3,000+ participants)

---

<div align="center">

**Interested in AI/ML, LLM engineering, and software development opportunities.**

[Explore my repositories](https://github.com/princeshs?tab=repositories) · [Connect on LinkedIn](https://www.linkedin.com/in/prince-kumar-iitp)

</div>
