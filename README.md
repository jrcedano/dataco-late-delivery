# DataCo late-delivery prediction and review triage

MSBA 503 class project. Can information available when an order is placed help a warehouse team prioritize the orders most likely to arrive late?

The primary notebook audits 180,519 line items, aggregates them into 65,752 unique orders, and compares six approaches on a chronological 60/20/20 split. It includes a majority baseline, logistic regression, Random Forest, linear SVM, K-nearest neighbors, and an artificial neural network (ANN).

## Saved presentation results

The supplied run selected ANN on validation. On the final test, Random Forest led in accuracy (71.90%) and ANN led in ROC-AUC (0.7623). Among the top 1,315 orders reviewed, Random Forest surfaced 1,242 late orders, ANN surfaced 1,241, and logistic regression surfaced 1,250. Random review would surface about 723 late orders on average. The review simulation measures retrospective detection. ANN reached its iteration limit before convergence.

## Run locally

Use Python 3.14. From this repository’s root folder:

```sh
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m notebook
```

On Windows PowerShell, use `py -3.14 -m venv .venv` and activate it with `.venv\Scripts\Activate.ps1`.

1. Download the [DataCo Smart Supply Chain dataset, version 5](https://doi.org/10.17632/8gx2fvg2k6.5).
2. Put `DataCoSupplyChainDataset.csv` and `DescriptionDataCoSupplyChain.csv` in `data/`. The main notebook also accepts the DataCo dataset in `DataCoSupplyChainDataset.xlsx` format.
3. Open [dataco_late_delivery.ipynb](dataco_late_delivery.ipynb) and select **Run All**. Results are written to `project_outputs/` and `MSBA_503_Project_Results.zip`.

The notebook retains the supplied run’s outputs for GitHub viewing. The original saved metrics were generated with scikit-learn 1.9.0. The setup pins 1.9.1, and reruns may vary slightly by environment. Raw files, trained models, per-order predictions, generated results, and local environments are excluded from Git.

## Optional exploratory analysis

[exploratory/line_item_triage.ipynb](exploratory/line_item_triage.ipynb) preserves the line-item expansion for reference. This experiment uses a different split, allows order overlap at a split boundary, and includes an illustrative financial scenario. Use the main notebook for order-level claims. To run the optional analysis, also install:

```sh
python -m pip install requests==2.34.2 beautifulsoup4==4.15.0 statsmodels==0.14.6
```

## Data citation

Constante, F., Silva, F., & Pereira, A. (2019). *DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS* (Version 5). Mendeley Data. DOI: 10.17632/8gx2fvg2k6.5.
