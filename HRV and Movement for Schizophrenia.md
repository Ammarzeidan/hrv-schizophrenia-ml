# HRV and Movement for Schizophrenia Detection



Using wearable-derived heart rate variability (HRV) and accelerometer data to distinguish people with schizophrenia from healthy controls,

and to test whether those same signals can predict symptom severity. MSc Data science research project (University of Lancashire).



#### Overview



The project was initially based on the question of whether wearable physiological data can predict schizophrenia symptom severity using PANSS scores.

However, based on finding that it could not, due to the small sample size, the project shifted to a second aim of determining whether the same data could be used to separate patients from controls.



Two modelling paths were built on the same dataset:

1. **Interpretable Baselines** - Linear/ Ridge/ Lasso/ ElasticNet/ and Random Forest regressors on engineered HRV and movement features for severity prediction.
2. **A Hybrid 1D-CNN-LSTM** - A deep learning model applied directly to windowed raw RR-interval sequences, for both severity prediction and patient-vs-control classification.



All deep learning evaluation uses Leave-One-Group-Out cross-validation, where each participant is held out as a group, so that no participant appears in both training and test folds.



#### Key Results



|**Task**|**Model**|**Validation**|**Headline Metric**|
|-|-|-|-|
|Patient vs. Control|1D-CNN-LSTM (Raw)|Leave-One-Group-Out|AUC 0.854|
||1D-CNN-LSTM (Raw)|Multi-seed CV|Mean AUC 0.839 SD 0.007|
||1D-CNN-LSTM (Raw)|Permutation Test|Observed 0.830 vs Null Mean = 0.49, <br />p = 0.02|
||SVM (Best Model)|Cross-validated|AUC 0.884|
|Severity (Regression)|1D-CNN-LSTM (Raw)|Leave-One-Group-Out|MAE 17.79 (Did not beat baseline mean)|
||Random Forest / Linear Baselines|Shuffle-split CV|MAE 17.3 (Did not beat baseline mean)|





At an optimised decision threshold the deep learning model reaches 0.82 accuracy, 0.93 sensitivity and 0.70 specificity.



The main finding is twofold, with wearable HRV and movement signals carrying a detectable, statistically significant patient vs. control signal, but not supporting symptom severity prediction at this sample size. The negative severity result is reported honestly instead of omitting. 



Notably, the feature-based interpretable models (SVM, AUC 0.88) matched or slightly exceeded the deep 1D-CNN-LSTM (0.85). This is expected as the sample size, since deep learning models usually require large amounts of data, and the learning curve suggests the deep approach is data-limited instead of being inferior, showing the deep model would benefit from more data.



The deep learning model remains the methodological core, as it shows that raw RR-interval sequences alone carry a permutation-validated signal, while the interpretable result sets a strong linear baseline benchmark. 





#### Additional Analyses



**Modality Ablation -** HRV-only AUC 0.868, movement-only 0.614, combined 0.882, which indicates that HRV carries most of the discriminative signal.



**Learning Curve -** Classification AUC rises with sample size (Around 0.52 at n=10, rising to around 0.85 at the largest sample tested), which suggests that performance is data-limited instead of being limited by method and would likely improve with a larger group.

#### 

#### Dataset



**30 Participants (Treatment and control groups)**



**HRV:** Per-participant RR-interval recordings (rr-interval \[ms]), used both for engineered features (SDNN, RMSSD, pNN20/50, mean/median RR, etc.) and as raw windowed sequences for the deep learning model.



**Movement:** Tri-axial accelerometer recordings, aggregated into magnitude, variability and activity-proportion features.



**Labels:** PANSS scores (Positive, Negative, General, Total) per participant.



*The datasets used in this project come from **Umbricht et al. (2020)***



#### Methodology



**Loading and Alignment -** Parse per-participant HRV and accelerometer CSVs, extract participant IDs and merge with PANSS labels.



**Feature Engineering -** Time-domain HRV features and movement summaries per participant.



**EDA -** Distributions, correlations with PANSS, PCA, and t-tests across severity groups.



**Baseline Modelling -** Regularised linear models and Random Forest with shuffle-split CV against a mean baseline.



**Clustering -** K-Means on PANSS sub-scales to derive symptom-profile groups, profiled against wearable biomarkers (Kruskal-Wallis tests).



**Deep Learning -** A 1D-CNN-LSTM on windowed RR sequences (300s windows, 150s stride), evaluated with Leave-One-Group-Out for severity regression, 3-class severity and binary patient-vs. control.



**Validation -** Multi-seed cross-validation, a permutation test to confirm the binary result is above chance, a modality ablation, and a learning-curve analysis.



#### Tech Stack



**Python . NumPy . Pandas . Scikit-Learn . TensorFlow/Keras . SciPy . Matplotlib . Seaborn . Google Colab**

#### 

#### Limitations



**Small Sample (n = 30) -** Results, especially the negative severity finding, should be read as exploratory.



**Leave-One-Group-Out Only -** Appropriate for the small sample size but external validation on an independent cohort is needed.

#### 

#### Author



**Ammar Zeidan - MSc Data Science**

