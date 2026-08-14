# Open Decisions

- **Fold count (k):** should k be fixed at 5, or should it scale with dataset size (e.g. smaller k for smaller datasets)?
- **Alpha (target error rate):** should this be fixed project-wide, or configurable per use case (EdTech, Healthtech, Enterprise RAG)?
- **Aggregation method:** median is currently used to combine per-fold thresholds — mean or a trimmed mean have not yet been ruled out and may be worth comparing.
- **Minimum dataset size:** what is the smallest n below which cross-conformal calibration should not be attempted at all, and the system should instead request more data?
- **Real-data source:** which real dataset (MMLU, Kaggle science QA, or Module 1's own calibration output) will be used for the final reported results in the paper?