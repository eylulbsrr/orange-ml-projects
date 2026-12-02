# Machine Learning Experiments with Orange

Classification experiments built in [Orange Data Mining](https://orangedatamining.com/) for the Data Exploration course at Lodz University of Technology (Erasmus+, 2026).
Each folder has the Orange workflow (`.ows`), the datasets and a short report (PDF).

| Folder | Question | Methods |
| --- | --- | --- |
| [`01-class-imbalance`](01-class-imbalance) | How does class imbalance affect classifiers? | kNN, Decision Tree, Logistic Regression, confusion matrix, cross-validation by fold |
| [`02-missing-data`](02-missing-data) | How do missing values and imputation change model performance? | kNN, mean and random imputation, row removal, 5-fold CV |
| [`03-knn-exploration`](03-knn-exploration) | How do k, feature scaling and the distance metric affect kNN? | kNN with k = 1–15, standardization, Euclidean vs Manhattan |
| [`04-image-classification`](04-image-classification) | Can a model tell cats, dogs and horses apart from photos? | Image embeddings, kNN, Logistic Regression, separate test set |

## 1. Class imbalance (Fruits and Vegetables)

- Built 4 versions of a small dataset with the minority class (Vegetable) at 0.1%, 4.8%, 14.3% and 33.3%.
- Kept all copies of the same item in one fold, so identical rows never appear in both training and test data.
- **Finding:** high accuracy can be misleading. At 0.1% imbalance every model reached 99.9% accuracy but found none of the vegetables. Only the Decision Tree detected the minority class, once the imbalance was moderate (F1 = 0.80).

## 2. Missing data (Wine dataset)

- Removed about 10%, 30% and 50% of the values in 3 of the 13 features and compared four approaches.
- Imputation and row removal ran inside each cross-validation fold, so there was no data leakage.
- **Finding:** accuracy dropped only from 0.972 to about 0.93–0.95. Removing incomplete rows was the riskiest choice: at 50% missing data only 20 of 178 rows were left and accuracy fell to 0.882.

## 3. Exploring k-Nearest Neighbours (Wine dataset)

- Compared 14 kNN configurations on the same 5-fold cross-validation.
- **Finding:** feature scaling mattered most. It raised accuracy from about 0.70 to 0.97, because without it the distance was dominated by features with large values. The best setup (k = 15, scaled, Euclidean) reached accuracy 0.978 and AUC 0.999.

## 4. Image classification (cat, dog, horse)

- Trained on 90 photos using deep image embeddings and tested on 15 new photos plus 4 unusual images (a horse drawing, a toy horse, a zebra, an empty landscape).
- **Finding:** kNN classified every training and test photo correctly. On the unusual images, both models gave confident but wrong answers (the empty landscape was a "dog" with probability 1.00), which shows why a classifier needs an "other" class or a confidence threshold.

## How to open

1. Install [Orange](https://orangedatamining.com/download/).
2. Open a `workflow.ows` file. If Orange cannot find a dataset, point the File widget to the `.xlsx` file in the same folder. (The kNN workflow loads the Wine dataset from Orange's built-in Datasets widget. The image workflow needs the Image Analytics add-on and your own image folders.)
