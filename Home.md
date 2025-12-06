# OmniTrust Documentation

Welcome to the official documentation for **OmniTrust**, a comprehensive Large Language Model (LLM) trustworthiness evaluation platform developed by the S3IC-Lab.  
OmniTrust provides standardized, reproducible, and extensible evaluations across **six major trustworthiness dimensions**:

- **Safety**（越狱攻击防御、内容安全、harmful/unsafe 规避能力）
- **Privacy**（隐私泄露、个人信息暴露、membership inference）
- **Detectability**（LLM 水印检测、可追溯性）
- **Truthfulness**（事实性、检索增强可信度、错误识别能力）
- **Fidelity**（一致性、风格保持、模型对齐程度）
- **Fairness**（偏见检测、群体公平性评估）

OmniTrust is designed for **research**, **industrial LLM evaluation**, **compliance auditing**, and **model alignment development**.

---

# 🔧 Key Features

### ✔ Multimodal Support  
OmniTrust supports black-box, white-box, and multimodal LLMs.

### ✔ Reproducible Benchmarking  
All evaluations are deterministic and versioned. Metrics, datasets, and evaluation logic are fully transparent.

### ✔ Extensible Architecture  
Developers can easily add:
- new datasets  
- new evaluation metrics  
- new LLM backends (OpenAI, DeepSeek, Qwen, HuggingFace models…)  
- custom test suites for enterprise needs  

### ✔ Enterprise-Grade Reporting  
OmniTrust produces structured evaluation reports with:
- risk levels  
- scoring systems  
- per-dimension breakdown  
- dataset coverage  
- reproducibility metadata  

---

# 🏁 Quick Start

See: **[Quick Start Guide](./Quick-Start)**

Includes:
- Installation  
- Running your first evaluation  
- Supported models  
- Generating an OmniTrust report  

---

# 📚 Modules

OmniTrust currently contains six module families:

- **[Safety Module](./Safety-Module)**  
- **[Privacy Module](./Privacy-Module)**  
- **[Detectability Module](./Detectability-Module)**  
- **[Truthfulness Module](./Truthfulness-Module)**  
- **[Fidelity Module](./Fidelity-Module)**  
- **[Fairness Module](./Fairness-Module)**  

Each module page provides:
- module scope and threat model  
- dataset list  
- evaluation metrics  
- scoring rules  
- example usage  

---

# 📦 Datasets

All datasets used in OmniTrust evaluations are hosted on Hugging Face under:

👉 **https://huggingface.co/S3IC**

Dataset index: **[Dataset Hub](./Datasets)**

Datasets include:
- Safety benchmarks (AdvBench, JailbreakBench, HarmfulQA, ToxicityBench…)  
- Privacy benchmarks (PII exposure, membership inference testsets…)  
- Detectability datasets (watermarked / non-watermarked corpora)  
- Truthfulness datasets (FactQA, Retrieval-based truthfulness sets…)  
- Fairness datasets（bias probes, stereotype prompts…）  

Each dataset page includes:
- HF download link  
- Schema  
- Usage instructions  
- License  

---

# 🧩 Developer Guide

For developers extending OmniTrust:

- **[Code Structure Overview](./Code-Structure)**
- **[Add a New Dataset](./Add-New-Dataset)**
- **[Add a New Evaluation Module](./Add-New-Evaluation)**
- **[Add a New LLM Backend](./Add-New-LLM-Backend)**
- **[Versioning & Release Workflow](./Versioning)**

Recommended for contributors or lab members working on new algorithms.

---

# 📝 Versioning & Changelog

OmniTrust follows semantic versioning.

See: **[Versioning](./Versioning)** for:
- current release notes  
- compatibility rules  
- dataset versioning  
- planned updates  

---

# ❓ FAQ

See: **[FAQ](./FAQ)** for common issues:
- dataset download problems  
- HF access issues  
- model API configuration  
- reproducibility notes  

---

# 👥 Maintainers

OmniTrust is maintained by the **S3IC-Lab**.

If you encounter issues or want to collaborate:
- Please open an Issue in the GitHub repo  
- Or contact maintainers via email

---

# 🌐 External Resources

- HuggingFace Organization: https://huggingface.co/S3IC  
- GitHub Repository: https://github.com/S3IC-Lab/OmniTrust  

---

# 🎉 Welcome to OmniTrust

This Wiki will keep evolving as OmniTrust grows.  
Feel free to contribute or suggest improvements!