# Vehicle Image Classification

ECEGR 4750 Machine Learning, Seattle University

Classifies vehicle photos as **cars, planes, trains, or boats**. We compared PCA + SVM models against a small CNN, using 3,187 images (resized to 32 × 32) from the [Vehicle Image Classification dataset](https://www.kaggle.com/datasets/mohamedmaher5/vehicle-classification) on Kaggle.

**Google Colab:** [Open the notebook](PASTE-YOUR-COLAB-LINK-HERE)

## Results

| Model | Test accuracy |
|---|---|
| PCA (50) + SVM rbf (original) | 73.2% |
| No PCA + SVM rbf | 74.0% |
| No PCA + SVM rbf, tuned (C = 10) | 76.2% |
| CNN | 85.4% |

## Files

- `Machine Learning Project Preliminary Results.pdf`: project paper
- `Vehicle_Classifier_Simple_With_Outputs.ipynb`: Colab notebook with all code and results
- `example_airplane.jpg`: example image for the "try your own image" feature

## How to run

Open the notebook in Google Colab, set **Runtime → Change runtime type → T4 GPU**, and run all cells. The dataset downloads automatically with `kagglehub`.

## Team

- **Makar Chernega**: machine learning code development, paper writing
- **Clifford Ecal**: project objectives, problem formulation, GitHub repository
- **Faith Man**: title, abstract, results analysis
- **Jr Zamora**: paper writing and technical documentation
