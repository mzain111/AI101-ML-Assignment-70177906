# \# B2 — Wine Review Score Prediction

# 

# \*\*AI-101 | Machine Learning Assignment — Pool B\*\*  

# \*\*Student:\*\* Muhammad Zain  

# \*\*Roll Number:\*\* 70177906  

# \*\*Section:\*\* A  

# \*\*Institution:\*\* The University of Lahore  

# \*\*Task:\*\* B2 — Predicting Wine Critic Scores from Tasting Notes and Metadata

# 

# \---

# 

# \## Project Overview

# 

# This project develops supervised machine learning models to predict wine critic scores using textual tasting notes and structured wine metadata.

# 

# The objective is to investigate how linguistic descriptions and contextual information such as price, variety, winery, and origin contribute to score prediction. Multiple regression models are evaluated, followed by a feature-ablation study to compare text-only, metadata-only, and combined representations.

# 

# The best-performing model is \*\*Ridge Regression with combined text and metadata features\*\*, achieving a test MAE of \*\*1.1695 points\*\* and an \\(R^2\\) of \*\*0.7652\*\*.

# 

# \## Dataset

# 

# \- \*\*Source:\*\* Wine Enthusiast Wine Reviews

# \- \*\*Platform:\*\* Kaggle

# \- \*\*Dataset:\*\* \[Wine Reviews — Zynicide](https://www.kaggle.com/datasets/zynicide/wine-reviews)

# \- \*\*Original records:\*\* 129,971

# \- \*\*Duplicate records removed:\*\* 9,983

# \- \*\*Cleaned records:\*\* 119,988

# \- \*\*Target variable:\*\* Wine critic score (`points`)

# \- \*\*Score range:\*\* 80–100

# 

# \### Features

# 

# | Feature Type | Examples |

# |---|---|

# | Text | Tasting notes / description |

# | Numeric | Wine price |

# | Categorical | Country, province, variety, winery, taster |

# 

# \## Methodology

# 

# The workflow includes:

# 

# 1\. Dataset inspection and exploratory data analysis.

# 2\. Duplicate removal and data cleaning.

# 3\. Text and structured feature preprocessing.

# 4\. TF-IDF vectorization of tasting notes.

# 5\. Transformation and encoding of structured metadata.

# 6\. Train, validation, and test split (80/10/10).

# 7\. Training and comparison of regression models.

# 8\. Feature-ablation analysis.

# 9\. Evaluation using MAE, RMSE, and \\(R^2\\).

# 10\. Error analysis and interpretation of model performance.

# 

# \## Models Evaluated

# 

# \- Mean Baseline

# \- Ridge Regression

# \- SGDRegressor

# \- LightGBM

# 

# Ridge Regression was evaluated using text-only, metadata-only, and combined features to examine the contribution of each information source.

# 

# \## Results

# 

# \### Test Set Performance

# 

# | Model | Feature Set | MAE | RMSE | R² |

# |---|---|---:|---:|---:|

# | \*\*Ridge\*\* | \*\*Combined\*\* | \*\*1.1695\*\* | \*\*1.4984\*\* | \*\*0.7652\*\* |

# | SGDRegressor | Combined | 1.2453 | 1.6041 | 0.7309 |

# | LightGBM | Combined | 1.2517 | 1.6071 | 0.7299 |

# | Ridge | Text Only | 1.3235 | 1.6860 | 0.7027 |

# | Ridge | Metadata Only | 1.8359 | 2.3221 | 0.4361 |

# | Mean Baseline | — | 2.5290 | 3.0923 | 0.0000 |

# 

# \### Key Findings

# 

# \- Combined text and metadata features produced the strongest overall performance.

# \- Ridge Regression outperformed the evaluated SGDRegressor and LightGBM models.

# \- Text-only features performed substantially better than metadata-only features.

# \- Combining tasting notes with metadata reduced MAE by approximately \*\*53.8% compared with the mean baseline\*\*.

# \- Prediction errors were higher for less frequent extreme critic scores.

# 

# \## Repository Contents

# 

# ```text

# B2\_Wine\_Reviews/

# ├── B2\_Wine\_Reviews.ipynb

# ├── B2\_all\_model\_test\_results.csv

# ├── B2\_ablation\_results.csv

# ├── 70177906\_B2\_Report.pdf

# ├── data/

# ├── figures/

# └── README.md

# ```

# 

# \## How to Run

# 

# 1\. Clone or download this repository.

# 2\. Open `B2\_Wine\_Reviews.ipynb` in Google Colab or Jupyter Notebook.

# 3\. Download the dataset from the Kaggle source linked above.

# 4\. Place the required dataset file in the notebook's expected data directory.

# 5\. Install any missing dependencies.

# 6\. Run the notebook cells sequentially, or use \*\*Runtime → Run all\*\* in Google Colab.

# 

# The notebook contains the preprocessing, model training, evaluation, and comparison workflow.

# 

# \## Evaluation Metrics

# 

# \- \*\*MAE:\*\* Mean Absolute Error; the primary evaluation metric.

# \- \*\*RMSE:\*\* Root Mean Squared Error; penalizes larger prediction errors.

# \- \*\*R²:\*\* Measures the proportion of target variance explained by the model.

# 

# \## Limitations and Future Work

# 

# \- Evaluation uses a single fixed train/validation/test split.

# \- Extensive hyperparameter search and confidence intervals were not performed.

# \- Near-duplicate reviews may remain in the dataset.

# \- Extreme critic scores are relatively uncommon, making them harder to predict accurately.

# 

# Future improvements could include cross-validated hyperparameter optimization, sentence embeddings, and additional analysis of duplicate removal and score extremes.

# 

# \## References

# 

# \- \[Wine Reviews Dataset — Kaggle](https://www.kaggle.com/datasets/zynicide/wine-reviews)

# \- \[Scikit-learn Documentation](https://scikit-learn.org/stable/)

# \- \[LightGBM Documentation](https://lightgbm.readthedocs.io/)

# 

# \## AI Use Disclosure

# 

# Generative AI tools were used for assistance with coding, debugging, explanations, and writing refinement. The notebook and reported results are based on the project's implemented workflow. The student is responsible for reviewing and understanding the submitted work.

# 

# \---

# 

# \*\*Author:\*\* Muhammad Zain  

# \*\*Course:\*\* AI-101 — Introduction to Artificial Intelligence  

# \*\*GitHub Repository:\*\* \[AI101-ML-Assignment-70177906](https://github.com/mzain111/AI101-ML-Assignment-70177906)

