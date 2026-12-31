# AI & Machine Learning Research Lab

A structured workspace for cataloguing, documenting, and studying open-source projects in machine learning, artificial intelligence, and adjacent research areas.

## Repository structure

```text
GitHub/
│
├── Machine-Learning/
│   ├── Classification/
│   ├── Regression/
│   ├── Ensemble-Learning/
│   ├── Neural-Networks/
│   └── Deep-Learning/
│
├── Trading-Research/
│   ├── Technical-Analysis/
│   ├── Statistical-Models/
│   ├── Time-Series/
│   └── Research-Tools/
│
├── Artificial-Intelligence/
│   ├── Multi-Agent-Systems/
│   ├── LLM-Applications/
│   ├── Reinforcement-Learning/
│   └── Explainable-AI/
│
└── Other-Projects/
```

## Main indexes

- [Project catalogue](PROJECT_CATALOG.md) — selected repositories and first-pass findings.
- [Project status](PROJECT_STATUS.md) — review progress, provisional classifications, and next steps.
- [Detailed analyses](Analyses/) — deeper technical notes.

## Catalogue rules

For each repository reviewed, record:

| Field | Description |
|---|---|
| Project | Repository name |
| Original URL | Upstream source URL |
| Category | Folder from the structure above |
| Language | Main programming language |
| Methods | Algorithms, models, and techniques actually found |
| Status | To review, README reviewed, source reviewed, tested, or archived |
| License | Upstream license and any relevant restrictions |
| Notes | Dependencies, limitations, security observations, and test results |

## Research standards

1. Read the documentation and inspect source code before claiming an algorithm is implemented.
2. Preserve upstream links, authorship, and license information.
3. Distinguish documented claims from verified behavior.
4. Use reproducible offline experiments and clearly identify datasets and metrics.
5. Do not run unknown scripts, binaries, or model artifacts without a safety review.
6. Do not treat experimental outputs as medical, financial, or other professional advice.

## Trading-research boundary

The Trading-Research area is for educational reading, historical-data analysis, statistical concepts, and offline experiments only. It does not provide live account connections, automated order execution, binary-options functionality, or wagering tools.

## Current progress

The agreed folder taxonomy is in place, with one refinement: **LLM-Applications** separates model runtimes and chat applications from agent orchestration. The first README-review batches are recorded in the project status tracker. README review is not source verification; algorithm claims, dependencies, licenses, and tests remain pending unless explicitly documented otherwise.
