### Rizal Dermawan Wally

Computer Science undergraduate at **BINUS University (B28 · Intelligent Systems / AI Engineering)**.  
I build reproducible ML pipelines, multi-sensor computer vision workflows, and local AI/robotics systems engineered around an **8 GB VRAM** budget.

Currently open to **AI/ML, Computer Vision, and Robotics internships** (remote or international).

**Portfolio:** [rizaldermawan.vercel.app](https://rizaldermawan.vercel.app) · **Resume:** [PDF (1-page ATS)](https://rizaldermawan.vercel.app/resume.pdf) · **Email:** [rizaldermawanw@gmail.com](mailto:rizaldermawanw@gmail.com)

---

#### Selected Projects

- **[lunar-landing-site-selector](https://github.com/dermawanw/lunar-landing-site-selector)** — 3-stage coarse-to-fine lunar hazard pipeline combining SLDEM2015 macro slope/roughness screening, tiled 640×640 YOLO11n crater detection (**0.744 test mAP@0.5**, 0.94 max recall across 3,234 images), and georeferenced LROC NAC + 1.5 m DEM fusion on Apollo 17 Taurus-Littrow, backed by 18 unit tests.
- **[kepler-exoplanet-hunter](https://github.com/dermawanw/kepler-exoplanet-hunter)** — Leakage-free NASA KOI classification with a 5-fold `kepid`-grouped LightGBM baseline (**0.9508 PR-AUC**, 0.9745 ROC-AUC across 7,587 KOIs) and a dual-branch PyTorch AstroNet-1D CNN on raw MAST light curves (**0.9219 vs. 0.8988 PR-AUC** on 76 matched held-out targets), plus error analysis.
- **[baymax](https://github.com/dermawanw/baymax)** — Local bilingual (EN/ID) 3D voice companion running within **8 GB VRAM**: `openWakeWord`, Silero VAD, Faster-Whisper, a deterministic pre-LLM emergency router, offline BM25 RAG (MedlinePlus, WHO, Kemenkes RI), fine-tuned `baymax-medgemma` on Ollama + SQLite memory, and a WebSocket bridge to a 10-state rigged Three.js scene.
- **[jarvis](https://github.com/dermawanw/jarvis)** — Local voice assistant and Obsidian RAG under an **8 GB VRAM** budget with a human-in-the-loop confirmation gate for write tools; fixed multi-turn QLoRA (`Qwen3-8B`) tool-calling degradation via next-token logit diagnostics (Turn-3 `P(<tool_call>)`: **0.314 → 0.996**).
- **[nutrition-care](https://github.com/dermawanw/nutrition-care)** — Multi-output calorie and macronutrient estimation from 3,260 Nutrition5k overhead plate images (EfficientNet-B0: **54.24 kcal MAE**, **R² 0.8545**; [Live Demo](https://nutrition-care-three.vercel.app)). *Team project: owned the EfficientNet-B0 architecture and PyTorch training pipeline.*
- **[titanic-ml-baseline](https://github.com/dermawanw/titanic-ml-baseline)** — Reproducible `scikit-learn` pipeline (5-fold stratified CV **0.802 ± 0.015**, Kaggle public score **0.77033**), error analysis, and pinned Conda environment.

---

#### Core Stack

- **Languages:** Python (3.11–3.12), TypeScript, C
- **ML & Deep Learning:** PyTorch, torchvision, Ultralytics (YOLO11n / YOLOv5), LightGBM, scikit-learn, QLoRA (Unsloth / Qwen3-8B)
- **Local AI & Scientific Python:** Ollama, ChromaDB, BM25, faster-whisper, openWakeWord, Kokoro, pandas, SciPy, rasterio, astropy, lightkurve
- **Interfaces & Tooling:** Next.js, Three.js, Streamlit, Gradio, pytest, GitHub Actions, Conda, uv
