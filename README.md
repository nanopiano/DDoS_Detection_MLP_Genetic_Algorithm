# DDoS Detection with an MLP and Genetic Algorithm

A comparative machine-learning study that detects Benign versus DDoS network traffic using a multilayer perceptron (MLP). The project also applies a small genetic algorithm (GA) to tune the MLP architecture and training hyperparameters.

The notebook includes exploratory data analysis, preprocessing, model training, held-out test evaluation, confusion matrices, ROC curves, and learning curves. The GA's measured improvement is small, so the report emphasizes its limitations as well as the results.

## Key Results

Both models were evaluated on the same untouched test set. DDoS is the positive class.

| Model | Accuracy | Precision | Recall | F1 | False Positive Rate | False Negative Rate | ROC AUC |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline MLP | 97.55% | 0.8957 | 0.9930 | 0.9419 | 2.89% | 0.70% | 0.9939 |
| GA-tuned MLP | 97.70% | 0.9033 | 0.9913 | 0.9452 | 2.66% | 0.87% | 0.9937 |

The GA increased test F1 by 0.0033 and reduced the false-positive rate by 0.23 percentage points. It also reduced recall slightly and increased the false-negative rate. ROC AUC remained effectively unchanged, indicating that the tuning produced only a modest threshold-level improvement.

The selected configuration has three hidden layers with 32, 64, and 32 units; ReLU activation; L2 strength of 0.001; learning rate of 0.001; batch size 256; no dropout; and up to 50 epochs.

## Dataset

The notebook expects a 500,000-row CSV dataset or a ZIP archive containing one CSV. The saved analysis contains:

- 500,000 original records and 8 columns
- 437 exact duplicate records
- 499,563 records after duplicate removal
- `Benign` and `DDoS` binary target classes

The original dataset source and license are not included in this repository. Before distributing or publishing results, add the dataset's source, version, acquisition instructions, and applicable license to this section.

The data directory is not committed. Place a CSV or ZIP file in a folder named `Lab4_Data` inside Google Drive, or upload one when running in Google Colab.

## Methodology

### 1. Data preparation

1. Remove complete duplicate rows.
2. Drop `Flow ID` and `Timestamp` to prevent identifier memorization.
3. Encode `Benign` as 0 and `DDoS` as 1.
4. Drop `Fwd Pkt Len Mean` because it is nearly identical to `Fwd Seg Size Avg`.
5. Treat `-1` in `Init Fwd Win Byts` and `Init Bwd Win Byts` as undefined TCP window values.
6. Create stratified 70% train, 15% validation, and 15% test splits.
7. Undersample training Benign records to a 2:1 Benign-to-DDoS ratio.
8. Calculate mild inverse-frequency class weights of approximately 0.75 for Benign and 1.50 for DDoS.
9. Fit median imputation and standard scaling on training data only, then apply the fitted transformations to validation and test data.

Median imputation and missing-value indicators preserve information about undefined TCP window values. After these steps, the model has six inputs: four retained numerical features and two missingness indicators.

### 2. Baseline model

The fixed baseline is a 64 -> 32 MLP with ReLU activation, L2 strength 0.0001, learning rate 0.001, batch size 256, up to 25 epochs, and 0.20 dropout. It uses Adam, binary cross-entropy, class weights, and validation-loss early stopping.

### 3. Genetic-algorithm search

The GA searches hidden-layer count, neurons per layer, activation, L2 strength, learning rate, batch size, maximum epochs, and dropout. It uses:

- 6 candidates per generation
- 3 generations
- Crossover, random mutation, and elitism
- Validation F1 as the fitness metric
- Stratified training and validation subsets of at most 30,000 and 15,000 rows

Only 14 unique configurations were evaluated. The test set was not used to select or rank configurations.

## Leakage and Validity Considerations

A random stratified split does not guarantee that repeated feature patterns remain separate. In this dataset:

- 94.15% of validation records contain an identical feature pattern in the training set
- 94.12% of test records contain an identical feature pattern in the training set

These overlaps can make held-out scores optimistic. Performance on genuinely unseen network behavior may therefore be lower.

Additional limitations:

- Undersampling discards Benign training observations.
- Class weighting and undersampling may shift the false-positive and false-negative trade-off.
- GA search uses smaller subsets, so the selected configuration may not be optimal for the full training set.
- Baseline and GA-selected models have different epoch budgets and dropout settings.
- The notebook reports a threshold of 0.5 for precision, recall, F1, FPR, and FNR; deployment should consider its operating-cost requirements.
- No external holdout or deployment dataset is included.

## Repository Structure

```text
.
|-- notebooks/
|   `-- ddos_mlp_genetic_algorithm.ipynb
|-- README.md
|-- requirements.txt
`-- .gitignore
```

## Setup and Reproduction

### Google Colab

1. Open `notebooks/ddos_mlp_genetic_algorithm.ipynb`.
2. Enable a GPU runtime if available.
3. Place the dataset CSV or ZIP in `/MyDrive/Lab4_Data`.
4. Run the notebook from top to bottom.

The notebook mounts Google Drive, uses an existing file in `Lab4_Data`, or accepts an uploaded CSV/ZIP file.

### Local environment

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/ddos_mlp_genetic_algorithm.ipynb
```

TensorFlow package availability varies by operating system and Python version. Colab is the most directly tested runtime.

## Dependencies

- NumPy
- pandas
- Matplotlib
- Seaborn
- scikit-learn
- TensorFlow

## Author

Nadeen Ahmad N.A
