# EliteTechIntern_Task2

┌─────────────────────────────────────────────────────────────┐
│                  ML PROJECT PIPELINE                        │
│                                                             │
│  RAW DATA          PREPROCESSING       FEATURE SELECTION    │
│  ┌─────────┐       ┌─────────────┐     ┌──────────────┐    │
│  │2000 rows│──────▶│ Impute NaN  │────▶│ ANOVA F-test │    │
│  │14 feats │       │ Encode Cats │     │ Mutual Info  │    │
│  │ 1 target│       │ StandardScl │     │ RF Importance│    │
│  └─────────┘       └─────────────┘     └──────┬───────┘    │
│                                               │ Top 10     │
│  MODEL TRAINING        TUNING          EVALUATION           │
│  ┌─────────────┐   ┌──────────┐    ┌───────────────────┐  │
│  │ Logistic Reg│   │GridSearch│    │ Confusion Matrix   │  │
│  │ Decision Tre│──▶│ Best GB  │───▶│ ROC / PR Curve     │  │
│  │ Random Forst│   │  Model   │    │ Threshold Analysis │  │
│  │ Grad Boost  │   └──────────┘    │ Feature Importance │  │
│  │ SVM / KNN   │                   └───────────────────┘  │
│  └─────────────┘                                           │
└─────────────────────────────────────────────────────────────┘

📈 Output Visualizations
File	Contents
01_eda.png	11-panel EDA dashboard (distributions, correlations, missing values)
02_feature_selection.png	ANOVA · Mutual Info · RF Importance · Aggregated rank
03_model_comparison.png	6-model comparison across 5 metrics + CV
04_evaluation.png	Confusion matrix · ROC · PR curve · Radar · Threshold analysis

🔑 Key Takeaways
Step	Decision	Rationale
Algorithm	Gradient Boosting	Best CV F1; handles non-linearity
Feature selection	Aggregated rank (3 methods)	Robust, avoids single-method bias
Split	70 / 15 / 15	Separate validation for tuning
Tuning	GridSearchCV + StratifiedKFold	Handles class imbalance
Threshold	Optimised for F1	Business may prefer recall > precision
