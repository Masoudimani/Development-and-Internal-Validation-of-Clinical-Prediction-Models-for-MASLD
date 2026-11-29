# Development and Internal Validation of Clinical Prediction Models for 7-Year Risk of MASLD

**A Prospective Population-Based Cohort Study in Iran (Amol Cohort Study)**

### Authors
Fahimeh Safarnezhad Tameshkel¹, Masoud Imani², Maziar Moradi-Lakeh³,*, Bahareh Amirkalali¹, Sahar Golpour-Hamedani¹, Azam Doost Mohammadian¹, Nima Motamed⁴, Mansoureh Maadi¹, Mehdi Nikkhah¹, Hadi Rezaei¹, Gholam Hossein Ashrafi⁵, Farhad Zamani¹*, Mohammad Hadi Karbalaie Niya¹,⁶

### Abstract
Metabolic dysfunction–associated steatotic liver disease (MASLD) affects approximately 38% of adults globally, making early identification of at-risk individuals critical for preventive intervention. This study developed and internally validated clinical prediction models for 7-year MASLD incidence using demographic, anthropometric, laboratory, and clinical parameters in an Iranian adult population. Data were drawn from the Amol Cohort Study, a prospective, population-based cohort in northern Iran that enrolled adults aged ≥18 years between 2009 and 2010, with follow-up from 2016 to 2017. Participants without ultrasound-detected hepatic steatosis at baseline and with ascertainable 7-year outcome data were included; missing values in baseline predictor variables were addressed using iterative imputation rather than case exclusion. Sixteen demographic, anthropometric, laboratory, and clinical variables were used to train and compare five algorithms, including logistic regression, random forest, XGBoost, naive Bayes, and multilayer perceptron, using stratified 5-fold cross-validation within a 70% training set, followed by evaluation on a held-out 30% internal test set. Incident MASLD was diagnosed using ultrasonography combined with cardiometabolic criteria. Of 2,361 participants (1,354 male [57.3%]; 1,007 female [42.7%]), 612 (25.9%) developed MASLD during follow-up. On the internal hold-out test set, logistic regression achieved the highest discrimination (ROC-AUC = 0.721), followed by random forest (0.717), XGBoost (0.713), the multilayer perceptron (0.711), and naive Bayes (0.688). Because the more complex algorithms did not demonstrate a clinically meaningful discrimination advantage, logistic regression was retained as the primary predictive model. A parsimonious four-predictor logistic regression model (age, BMI, ALT, and triglycerides) and the recalibrated Hepatic Steatosis Index showed similar test-set discrimination (ROC-AUC 0.723 and 0.727, respectively) and net benefit, so the additional predictors in the 16-predictor model did not demonstrate incremental predictive value in this test set. These findings do not establish model equivalence. In multivariable analyses, BMI, ALT, and triglycerides were independently associated with increased odds of incident MASLD, whereas age and Anti-HBs positivity were inversely associated. External validation in independent populations and prospective studies is required before clinical use.

### Repository Contents
* `Codes.ipynb`: The main Jupyter Notebook containing the full analysis pipeline, including data preprocessing, multiple imputation, model training, hyperparameter tuning, threshold optimization (Youden's J), bootstrap confidence intervals, calibration, and Decision Curve Analysis (DCA).
* `requirements.txt`: Python environment dependencies.

### Note on Data Privacy
Due to ethical restrictions and patient confidentiality guidelines (Ethics Committee of Iran University of Medical Sciences: IR.IUMS.FMD.REC.1403.312), the original patient-level dataset  cannot be shared publicly.

### How to Run
1. Clone this repository.
2. Install the dependencies: `pip install -r requirements.txt`
3. Run the Jupyter Notebook `Code_for_analysis.ipynb`.

PS: If you get this error "Unable to render code block" use the link below... 
### https://nbviewer.org/github/Masoudimani/Development-and-Internal-Validation-of-Clinical-Prediction-Models-for-MASLD/blob/README/Code_for_analysis.ipynb
