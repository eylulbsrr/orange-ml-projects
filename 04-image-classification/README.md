# Image Classification: Cat, Dog or Horse

Image classifier built in Orange with deep image embeddings. Full write-up: [`report.pdf`](report.pdf).

## Data

- 90 training photos (30 cats, 30 dogs, 30 horses) and a separate test set of 15 photos, from [Pexels](https://www.pexels.com).
- 4 unusual images to probe the model's limits: a horse drawing, a plush toy horse, a zebra and an empty landscape.
- The photos are not included here (Pexels license and file size).

## Workflow

Import Images → Image Embedding → kNN and Logistic Regression → Test and Score (stratified 5-fold CV) → Confusion Matrix, plus a second branch that sends the test images to Predictions.

## Results

| Model | CV accuracy (90 photos) | Test accuracy (15 new photos) |
| --- | --- | --- |
| kNN | 1.000 | 1.000 |
| Logistic Regression | 0.989 | 0.933 |

On the unusual images both models were confidently wrong: the horse drawing became a cat and the empty landscape a dog (probability up to 1.00). A model with only three classes has to pick one of them, so high confidence does not mean a correct answer.
