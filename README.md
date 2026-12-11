## Chun-Yi Lee ｜ 李俊毅

**Data scientist working on high-dimensional, noisy, multimodal data: industrial sensors, finance, language and signals.**

I build data and AI systems that ship and can be measured: citation-grounded RAG with a validated LLM-judge layer, a zero-trust gateway for AI agents, multi-agent and quantitative research on Taiwan equities, Chinese conversation analytics, and a live registration and payment platform that I built and run on my own. Ten years of neuroimaging and behavioral research made rigorous evaluation on noisy data a habit; I now apply it to manufacturing, financial and language data.

📍 Taipei, Taiwan · Open to data science, ML and AI engineering roles in Taiwan
🌐 [Portfolio](https://jamesleecy.github.io/en/) · [CV (PDF)](https://jamesleecy.github.io/assets/CV_ChunYiLee.pdf) · [LinkedIn](https://www.linkedin.com/in/chun-yi-lee-1778ab1a1/) · 中文版網站：[jamesleecy.github.io](https://jamesleecy.github.io)

---

### Selected work

**[paper-rag-copilot](https://github.com/JamesLeeCY/paper-rag-copilot)**: citation-grounded RAG with measured hallucination rates
A strictly citation-grounded RAG assistant over a PhD dissertation and journal PDFs, with an evaluation harness for its answers and a second harness that checks whether the LLM judges doing the measuring can be trusted.
> Retrieval is the easy half. Citation-forcing prompts, verbatim-quote checks and a validated LLM judge (phi4, false-accept rate 5% [2–15%]); section-aware chunking reaches Hit@5 100% vs 88% for fixed-length chunks; a claim-by-claim audit raised strict citation precision from 84% to 97%. Against an ungrounded baseline, the grounded design handles questions the source cannot answer far better (88% vs 24% correct, p < 0.001). Every rate comes with a confidence interval, and everything runs locally.
> `RAG` `hybrid search` `prompt & context engineering` `LLM-as-judge` `hallucination evaluation` `Ollama`

**[zt-agent-gateway](https://github.com/JamesLeeCY/zt-agent-gateway)**: zero-trust control for enterprise AI agents
A gateway between an AI agent and its MCP tools that authorizes, evaluates and audits every tool call (NIST SP 800-207 applied to agents): OPA policies, taint and PII tracking, output-side DLP, and a hash-chained audit log.
> In a prompt-injection demo, the same malicious email leaks customer data without the gateway and is blocked with it, while the user's legitimate task still completes. On replayed AgentDojo attacks, no attack got through in the workspace, banking and Slack suites; when qwen2.5:7b was actually fooled, successful banking attacks dropped from 26 to 0. With human approval, the cost was 0–6 fewer completed normal tasks per suite.
> `AI security` `prompt injection` `MCP` `OPA / Rego` `FastAPI` `AgentDojo`

**[precision-weighted-investment-agent](https://github.com/JamesLeeCY/precision-weighted-investment-agent)**: from multi-agent research to a market-neutral strategy
Five expert agents (fundamentals, news, macro/flows, supply-chain knowledge graph, technicals) combined by precision weighting borrowed from predictive processing, tested on a survivorship-bias-free Taiwan-equity universe (8,475 walk-forward predictions).
> Honest result: the agents cannot predict direction, but the evaluation found within-sector ranking, which led to a market-neutral monthly revenue surprise long-short strategy (fv5; backtest Sharpe 1.64 net of costs and borrow fees, design chosen in-sample). Rules are frozen and pre-registered, and forward results are logged every month; an AI sub-agent generates pre-registered idea cards tested with Holm correction.
> `multi-agent` `LLM` `walk-forward backtesting` `information coefficient` `forward validation` `MCP` · [research site →](https://jamesleecy.github.io/precision-weighted-investment-agent/)

**[optiver-close-auction](https://github.com/JamesLeeCY/optiver-close-auction)**: Nasdaq closing-auction price prediction
Predicts each stock's 60-second move relative to a synthetic index during the Nasdaq Closing Cross (Optiver / Kaggle).
> Purged walk-forward CV split by date with an embargo, an untouched holdout, and CI leakage tests that tamper with future data and check past features do not change. LightGBM + MLP ensemble: CV MAE 6.1404, holdout MAE 5.8138, about 2.5% better than predicting zero on both.
> `LightGBM` `PyTorch` `time-series CV` `leakage testing` `market microstructure`

**PACLIC 40 registration**: conference registration and payment system ([live site](https://registration.linguistics.ntu.edu.tw), private repo)
Sole developer and operator of the registration and payment platform for an international academic conference at National Taiwan University (Dec 2026).
> Took over a legacy system (NestJS, Next.js, PostgreSQL) and launched in 8 days (82 merged PRs). Served 196 registrants from 26 countries and processed NT$1.25M (~US$39K) through NewebPay with an 88% payment-completion rate; absorbed a 3× sign-up surge before the early-bird deadline with no system changes. CI/CD, 2 backend replicas, nightly encrypted backups to 3 locations.
> `TypeScript` `NestJS` `Next.js` `PostgreSQL` `Docker` `GitHub Actions`

**[line-chat-triage](https://github.com/JamesLeeCY/line-chat-triage)**: Chinese conversation risk triage
Health triage over LINE work groups: six business-time-aware indicators, a non-compensatory escalation tripwire and automated PDF reports, with LINE webhook and Telegram ingestion.
> Turns unstructured Chinese chat logs into ranked, actionable risk signals. On a 100-group synthetic benchmark with programmatically planted ground truth, calibrating the rule system raised risk-level accuracy from about 48% to 98–100% on two fresh validation sets. In stock-community mode, an entropy time series predicts topic shifts (AUC 0.62 → 0.71).
> `Chinese NLP` `semantic entropy` `LLM labeling` `synthetic benchmark` `FastAPI`

**[semiconductor-quality-ml](https://github.com/JamesLeeCY/semiconductor-quality-ml)**: semiconductor quality and yield prediction
Anomaly detection and yield prediction across three public manufacturing datasets: a static snapshot (SECOM), in-process time series (PHM 2016 CMP) and a production routing graph (Bosch).
> Method choice should follow the structure of the data. MSE 6.24 on the official PHM CMP test set; diagnostics gate model selection (for example, a virtual-metrology R² of 0.993 falls to 0.897 within the main cluster), keeping false gains out of deployment.
> `imbalanced classification` `concept drift` `virtual metrology` `GNN` `XGBoost` · [full analysis →](https://jamesleecy.github.io/semiconductor-quality-ml/)

**[fmri-video-feature-analysis](https://github.com/JamesLeeCY/fmri-video-feature-analysis)**: video feature extraction and temporal alignment
Per-TR (0.752 s) visual, motion, semantic and object-level features from naturalistic video, extracted with OpenCV, HOG and YOLOv8 and turned into regressors for fMRI analysis.
> `computer vision` `YOLOv8` `feature engineering` `multimodal time-series`

**Side projects (browser games):** [Taiwan Gold Volley](https://jamesleecy.github.io/beach-volley-duel/) ([code](https://github.com/JamesLeeCY/beach-volley-duel)), a 2D volleyball game with a deterministic engine, rollback netcode over WebRTC and Playwright-gated deploys; [Contested Shores: Taiwan 1661–1930](https://jamesleecy.github.io/contested-shores/) ([code](https://github.com/JamesLeeCY/contested-shores)), a real-time strategy game across seven historical campaigns.

All projects were built with Claude Code as a development assistant.

---

### Tools

`Python` `R` `MATLAB` `SQL` `TypeScript` `JavaScript`
`scikit-learn` `XGBoost` `LightGBM` `PyTorch` `graph neural networks` `time-series analysis`
`RAG` `LLM evaluation` `multi-agent systems` `MCP` `Ollama` `ChromaDB`
`OpenCV` `YOLOv8` `signal processing`
`FastAPI` `NestJS` `Next.js` `PostgreSQL` `Docker` `OPA`
`walk-forward backtesting` `model calibration` `experimental design` `Claude Code`

---

### Background

- **Quant research**: Research Consultant at WorldQuant BRAIN (since Aug 2026, paid consulting contract, Gold level). Delivered 65 equity signals that passed quality, robustness and correlation checks (median in-sample Sharpe 1.98) across U.S., global and European markets, using an automated pipeline that has run 7,600+ simulations.
- **Research**: PhD candidate in Interdisciplinary Neuroscience at National Taiwan University and Academia Sinica, expected March 2027; Scientific Researcher at Academia Sinica (joint appointment with NTU). Built end-to-end pipelines for 1.9 TB of fMRI data and cut a core permutation test from 2.1 days to 3.3 hours. Two first-author publications (*Journal of Psychiatry and Neuroscience* 2023, *Biological Psychology* 2021).
- **Industry**: R&D Project Manager at UCarer (Mar–Aug 2021), running a dementia-delay program across three external partners, including cloud platform and API planning.
- **International**: Visiting scholar at Brandeis University near Boston (2024–2025, Taiwan MOE-funded), coordinating a Taiwan–U.S. cross-site neuroimaging data platform and working daily in English. Fundraising co-lead for the BTBA Symposium (US$37K raised), and organizing committee member and keynote moderator at the 2024 TAAB Annual Symposium in New York.

---

### Contact

[chunyilee0102@gmail.com](mailto:chunyilee0102@gmail.com) ·
[LinkedIn](https://www.linkedin.com/in/chun-yi-lee-1778ab1a1/) ·
[jamesleecy.github.io/en](https://jamesleecy.github.io/en/)
