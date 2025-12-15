# Rising Fast, Prone to Risk: How Open-Source LLM-Powered Apps Are Designed and Secured

This is the replication package of AIxSE'25 paper.

## Overview

This package includes the full dataset, scripts, and documentation needed to reproduce the key findings of our study on 89 open-source LLM-powered applications (LPAs). Our analysis investigates architectural decisions, deployment strategies, and security practices across popular GitHub-hosted LPAs.


## Repository Structure

- `github_repo_scraper.py` to obtain github repositories with llm-related keywords 
- `lpa_repo_study_summary-AIxSE25.xlsx` contains the initial dataset and our manually analyzed results



## Included Data Attributes

Each LPA in our dataset is annotated with multiple attributes, including but not limited to:

- **Primary Programming Language**
- **Used LLMs & Access Mode (Local / Remote)**
- **Deployment Environment**
- **Authentication & Access Control**
- **Caching, Logging, and Telemetry**
- **Support for Personal File Uploads**
- **Purpose Category (e.g., RAG Tool, Developer Tool, etc.)**

See our paper for the full list and values.

## Citation

If you use this dataset or code, please cite our paper:

```bibtex
@inproceedings{llm-apps-2025,
  title     = {Rising Fast, Prone to Risk: How Open-Source LLM-Powered Apps Are Designed and Secured},
  author    = {Julia Gomezrangel, Alvaro Vazquez, Young Lee, Kadir Alpaslan Demir, Bozhen Liu},
  booktitle = {Proceedings of the Artificial Intelligence x Software Engineering (AIxSE)},
  year      = {2025},
  publisher = {AIxSE},
  note      = {Accepted papers submitted for inclusion in IEEE Xplore}
}
```
