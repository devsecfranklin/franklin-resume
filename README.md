# Franklin Diaz

[![GitHub](https://img.shields.io/badge/GitHub-devsecfranklin-blue?logo=github)](https://github.com/devsecfranklin)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0003--4586--8500-A6CE39?logo=orcid&logoColor=FFFFFF)](https://orcid.org/0000-0003-4586-8500)
[![build - career documents](https://github.com/devsecfranklin/franklin-resume/actions/workflows/latex.yaml/badge.svg)](https://github.com/devsecfranklin/franklin-resume/actions/workflows/latex.yaml)
[![Security & Integrity Scan](https://github.com/devsecfranklin/franklin-resume/actions/workflows/security-scan.yml/badge.svg)](https://github.com/devsecfranklin/franklin-resume/actions/workflows/security-scan.yml)

---

## About

This repository is my living resume — built in LaTeX, version-controlled, and always up to date.

## Quick Links

| | |
|---|---|
| 📄 **Resume** | [Download PDF](resume/resume.pdf) |
| 🧭 **Job Search Pipeline** | [Architecture & Scout Overview](https://www.bitsmasher.net/jobsearch/) |

## Autonomous Job Search Pipeline

This repository serves as the **upstream Ground Truth** for an autonomous 5-layer job discovery and application pipeline ([bitsmasher.net/jobsearch](https://www.bitsmasher.net/jobsearch/)):

- **Anti-Hallucination Ground Truth:** Verified LaTeX source files in `resume/sections/` (`experience.tex`, `skills/skills.tex`, `education.tex`, `activities.tex`) anchor 5-pillar fit scoring (`evaluator.py`, `jetson_scorer.py`) and prevent claim drift.
- **Deterministic Tailoring:** Role-specific resumes reuse these canonical `\input{}` sections under strict word-count and `pdfinfo` page-budget constraints.
- **ATS Discovery & SSOT Tracking:** `job_scout.py` polls public ATS JSON APIs (Ashby, Greenhouse, Lever) and synchronizes application state through `applications.yaml`.

---

*See [BUILD.md](docs/BUILD.md) for local build instructions and project structure.*
