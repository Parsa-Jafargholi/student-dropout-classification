# Student Dropout Classification

Can first-semester results help a university identify students who may need support? This project compares classifiers that use information available by the end of semester one to predict three recorded outcomes: Dropout, Enrolled and Graduate.

[Analysis notebook](notebooks/student_dropout_classification.ipynb) · [Full project report](reports/student_dropout_report.pdf) · [Dataset setup](data/README.md) · [Model comparison CSV](results/model_comparison.csv)

## Dataset and prediction window

The UCI student dataset contains 4,424 students from a Portuguese higher education institution, 36 input columns and no missing values or exact duplicate rows. Graduate is the largest class (2,209), followed by Dropout (1,421) and Enrolled (794). The notebook first screens the Dry Bean and Customer Personality datasets alongside the student records, then examines admission characteristics, grade distributions and semester performance in the selected dataset.

Second-semester measurements are excluded from the main models so that a tutor could use the results before the second semester. A separate experiment measures the effect of waiting for later information.

## Notebook workflow

1. Audit the candidate datasets, class frequencies and feature types.
2. Explore first-semester unit counts, grades and pass rates. Distinguish categorical codes from numerical measurements.
3. Engineer semester features and reserve a stratified test set of 885 students. Rank features, select ten inputs and oversample the minority classes in training.
4. Tune the neighbour count for KNN and the maximum depth of an entropy-based decision tree using macro F1. This metric gives equal weight to all three outcomes.
5. Compare the fitted models with a majority-class baseline and ensemble alternatives. Inspect confusion matrices, cross-validation scores, subgroup recall and the effects of removing Gender.

## Results

| Model | Test accuracy | Test macro F1 |
| --- | ---: | ---: |
| Always predict Graduate | 0.4994 | 0.2221 |
| KNN, 27 neighbours | 0.6497 | 0.6116 |
| Decision tree, depth 4 | 0.6893 | 0.6332 |
| Random forest, depth 8 | 0.6859 | 0.6415 |

The depth-limited forest achieved the highest first-semester macro F1 in the report. The decision tree provides a readable alternative. It found 175 of the 284 students who later dropped out, missed 109 and produced 53 false alerts. Its recall was 81% for Graduate and 47% for Enrolled. Those differences matter when planning staff time and deciding who receives an outreach invitation.

## Fairness and validation limits

The tree identified about 58% of women and 66% of men who later dropped out. Removing Gender retained overall accuracy at 68.93%, while dropout recall remained lower for women. The cause of the gap requires further study.

The exploratory analysis uses the full dataset. Some preprocessing precedes the inner validation split, feature selection precedes the five-fold checks, and later comparisons reuse the test set. Performance on future cohorts remains unmeasured. The project evaluates signals for voluntary support and human review.

## Reproduce the analysis

Install the dependencies and follow the [dataset instructions](data/README.md) for all three downloads. From the repository root, run:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/student_dropout_classification.ipynb
```

Run the notebook cells in order. Saved outputs are included for readers without the datasets. The metrics above are transcribed from the supplied report.
