# Startup Investment Predictor

A machine learning model that predicts whether a startup is a viable investment 
using Random Forest Classification, trained on a public startup funding dataset. 
The model simulates VC decision-making and outputs a binary recommendation 
plus the top 5 features that influenced the decision.

## Motivation
Venture capital decisions are high-stakes and often opaque. I built this to bring 
transparency and repeatability to investment analysis, incorporating not just 
quantitative startup metrics but qualitative founder traits like resilience, which 
real investors weigh heavily but most models ignore.

## Methodology
- **Model:** Random Forest Classifier (scikit-learn, 80/20 train/test split)
- **Platform:** Python in Google Colab
- **Dataset:** Public startup funding dataset
- **Inputs:** 20+ metrics including funding rounds, startup milestones, 
  and founder resilience indicators
- **Engineering:** Data cleaning, feature engineering, one-hot encoding, 
  input simulation, handling of unseen input categories
- **Output:** Binary prediction (invest / don't invest) + top 5 contributing factors

## Results
| Metric | Score |
|--------|-------|
| Accuracy | 98% |
| Precision | 97% |
| Recall | 96% |
| AUC | 0.99 |

*Validated on cleaned dataset with balanced labels and holdout test set.*

## Key Innovations
- Simulates real VC behavior through startup performance indicators
- Incorporates qualitative founder traits alongside quantitative metrics
- Explains each decision with the top 5 contributing features
- Handles unseen input categories gracefully (e.g. new geographic regions)

## How to Run
Open the notebook directly in Google Colab — no local setup required:
[Open in Google Colab](https://colab.research.google.com/drive/1eDZsPJLZi2mmb9srq6Jg34QCh4KfIqV9)

## What I'd Improve Next
- Expand the dataset beyond public funding data to include private/bootstrapped 
  startups for better generalization
- Experiment with XGBoost or ensemble stacking to compare against Random Forest
- Build a lightweight web interface (Streamlit) so non-technical users can 
  interact with predictions directly
