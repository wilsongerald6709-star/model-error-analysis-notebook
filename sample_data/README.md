# Model Error Analysis Notebook

A reproducible workflow for **categorizing, quantifying, and visualizing recurring error patterns** in AI/model outputs — the kind of root-cause analysis used to turn scattered QA notes into an actionable report for a model team.

## Why this exists

Spotting *that* a model has issues is easy. Spotting *which* error types are most frequent, whether they cluster around specific input types, and how they trend over time is what actually drives fixes. This notebook turns a raw log of flagged errors into a structured breakdown.

## Project structure

```
model-error-analysis-notebook/
├── error_analysis.ipynb        # Main analysis notebook
├── sample_data/
│   └── model_errors.csv        # Example error log
└── README.md
```

## What the notebook covers

1. **Load & clean** a raw error log (prompt, response, error category, severity, date)
2. **Categorize** errors into buckets (e.g. factual error, formatting error, refusal error, instruction miss, hallucination)
3. **Quantify** frequency by category and severity
4. **Visualize** error distribution (bar chart) and trend over time (line chart)
5. **Summarize** top recurring issues with a short root-cause note for each, ready to hand to a model/product team

## Sample error categories used

| Category | Example |
|---|---|
| Factual Error | Incorrect date, statistic, or named entity |
| Instruction Miss | Response ignores part of the prompt |
| Formatting Error | Wrong output structure (e.g. missing required fields) |
| Hallucination | Fabricated fact, source, or citation |
| Refusal Error | Model declines a benign, answerable request |

## Usage

```bash
pip install pandas matplotlib
jupyter notebook error_analysis.ipynb
```

Swap in your own error log at `sample_data/model_errors.csv` (same column structure) to reuse the analysis on real data.

---
*Built to demonstrate error analysis / root-cause analysis workflows used in AI/ML quality evaluation roles.*
