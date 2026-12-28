# Animesh Pathak

**B.Tech CSE @ IIIT Naya Raipur** · LLM evaluation & medical NLP · full-stack & mobile

[Google Scholar](https://scholar.google.com/citations?hl=en&user=HrrxBDwAAAAJ) · [LinkedIn](https://www.linkedin.com/in/animesh-pathak-5409bb330) · [alphaXiv](https://www.alphaxiv.org/@animesh-pathak) · [Email](mailto:animesh24100@iiitnr.edu.in)

Third-year computer science undergraduate working on language-model evaluation and clinical NLP, and building the retrieval, agent, and application layers around those models. Currently open to research, ML engineering, and software engineering internships.

## Research

- **Hindsight-Guided Rationale Distillation for Rare Disease Diagnosis** — Aarav Singh, **Animesh Pathak**, Navyansh Singh · AACL-IJCNLP 2026 SRW · [ACL Anthology](https://aclanthology.org/2026.aacl-srw.10/) · [code](https://github.com/animeshpthk/hindsight)
- **When "Neutral" Means Irrelevant: A Construct-Validity Audit of NormAd-ETI** — Aarav Singh, **Animesh Pathak**, Christian Hoang, Navyansh Singh, Avantika Singh · [arXiv:2611.32614](https://arxiv.org/abs/2611.32614)
- **Fallacy Benchmarks Measure Scheme Recognition, Not Fallacy Detection** — Navyansh Singh, **Animesh Pathak**, Aarav Singh · [arXiv:2609.18644](https://arxiv.org/abs/2609.18644)

## Selected projects

**[exllamav3-860M — Radeon 860M / gfx1152 tuning fork of ExLlamaV3](https://github.com/animeshpthk/exllamav3-860M)** · ExLlamaV3, HIP/ROCm, PyTorch, C++
Modified exllamav3 for AMD Radeon 860M / gfx1152 (Krackan, 8 CU / 4 WGP, 22.35 GiB shared GTT), adding gfx1152 WMMA routing, mixed-K fused MoE kernels, deeper GEMV pipeline, MoE concurrency clamps and actionable OOM diagnostics. Measured up to +40.4% prefill and +60.9% decode on one Radeon 860M machine (Qwen4-35B-A3B-EXL3-KFC-3.50bpw, interleaved upstream vs fork) with identical greedy digests and logits KLD checks. Experimental personal fork; not upstream-endorsed.

**[llama-cpp-860M — benchmark-first llama.cpp fork for RDNA3.5 iGPUs](https://github.com/animeshpthk/llama-cpp-860M)** · llama.cpp, HIP/ROCm, Vulkan, C++
Seven-patch series for AMD Radeon 860M / gfx1152 with a reproducible measurement harness and full-vocabulary KL quality gate; long-context prefill up to 236.6 T/s vs 96.1 T/s upstream (+146.3%) at 128K. Upstream llama.cpp PR #34371 merged 2026-12-14.

**[MAATI — village data management app](https://github.com/animeshpthk/maati-app)** · Flutter, Dart, Dio/Retrofit, GoRouter, JWT
Sole developer of a 32-screen mobile client (~18K lines) for field officers across four ranks: 54 REST endpoints, rank-gated approve/reject workflows, photo/document uploads, and English/Hindi localization. Android releases ship through GitHub Actions.

**[Dsyphr — on-device multilingual chat](https://github.com/Dsyphr/App)** · Kotlin, Jetpack Compose, Supabase, IndicTrans2 + IndicXlit (ONNX)
21 Indic languages + English with fully offline translation and on-device romanized-input transliteration; signed v1.0.11 closed beta with both INT8 model directions and a Wi-Fi-first in-app updater. Supabase Auth/Postgres/RLS/Realtime, Google sign-in, FCM, block/report, read receipts, and search.

**[MediGraph — knowledge-graph diagnostic engine](https://github.com/CBOW-submission/MedApp)** · FastAPI, PrimeKG, MedSpaCy
Backend for ranking 1,464 rare diseases over a knowledge graph with explicit symptom-coverage scoring. Team project; UDBHAV Inter-IIIT finalist.

**[Clinical AI Agent — rare-disease scanner](https://github.com/cbow-hacksagon/Main)** · LangGraph, FAISS, Next.js, CopilotKit, Supabase
Clinical agent with retrieval over 69,146 case reports, a human-in-the-loop follow-up flow, and a doctor dashboard. Team project; IEEE Hacksagon finalist.

**[MediPurse — clinic platform with AI diagnosis](https://github.com/abhay1074/Medi-Purse)** · FastAPI, SQLAlchemy, LightGBM, SHAP
Realist router (MRR@10 0.518 → 0.832 on synthetic cases), FastAPI backend, four-call explanation refinement with citation validation, evaluation, and security hardening. Team project with Aarav Singh (retrieval and explanation engine) and Abhay Yadav (frontend).

## Stack

`Python` `Kotlin` `Dart` `TypeScript` · PyTorch, TRL, Unsloth, PEFT/QLoRA, LightGBM · llama.cpp, ExLlamaV3, ROCm/HIP, Vulkan · FastAPI, Django, Next.js, React · Flutter, Jetpack Compose · FAISS, LangGraph, PrimeKG · IndicTrans2/IndicXlit, ONNX Runtime · PostgreSQL, SQLite, Supabase, Firebase

## Contact

- Email: [animesh24100@iiitnr.edu.in](mailto:animesh24100@iiitnr.edu.in)
- LinkedIn: [animesh-pathak-5409bb330](https://www.linkedin.com/in/animesh-pathak-5409bb330)
