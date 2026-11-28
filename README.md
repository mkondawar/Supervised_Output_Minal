
## Research Objective

Traditional fraud detection models generally treat transactions as independent rows in a tabular dataset. This project investigates whether graph machine learning can improve fraud detection by modeling relationships between transactions and connected entities.

The system represents fraud-related data as a graph and applies GraphSAGE to learn node representations from neighboring nodes.
We also explore other training models and do comparative analysis



## Project Structure

```text
Graph-Fraud-Detection-AI/
│
├── src/
│   ├── data_generator.py
│   ├── graph_builder.py
│   ├── prepare_pyg_data.py
│   ├── visualize_fraud_ring.py
│   ├── models/
│   │   └── graphsage.py
│   └── training/
│       └── train_graphsage.py
├── data/
│   ├── raw/
│   └── processed/
│
├── results/
│   ├── graphsage_metrics.csv
│   ├── graphsage_predictions.csv
│   └── graphsage_training_history.csv
│
├── .gitignore
├── requirements.txt
└── README.md
```

## Project Setup

### Prerequisites

- Git
- Python 3.10 or newer
- At least 8 GB of RAM is recommended
- A virtual environment tool (the built-in `venv` module is used below)

### 1. Clone the Repository

Open a terminal and run:

```bash
##git clone <url.git>
git clone https://github.com/sheetal0101/fraudRingDetection.git
cd FraudRing-Detection
```

### 2. Create and Activate a Virtual Environment

**Windows PowerShell:**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use Command Prompt instead:

```cmd
.venv\Scripts\activate.bat
```

**macOS or Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Confirm that the environment is active. Your terminal prompt should contain `(.venv)`.

### 3. Install the Dependencies

Upgrade pip and install the project requirements:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The requirements include NumPy, pandas, NetworkX, Matplotlib, scikit-learn, PyTorch, PyTorch Geometric, and XGBoost.

## Running the Project

Run the pipeline from the repository root. The scripts must be run in this order:

```bash
python src/data_generator.py
python src/graph_builder.py
python src/prepare_pyg_data.py
python src/training/train_graphsage.py
python src/visualize_fraud_ring.py
```

The pipeline generates synthetic data in `data/`, creates graph and PyTorch Geometric data files in `data/processed/`, and writes the trained model and evaluation results to `results/`.

Raw data and processed data directories are local and may not be tracked by Git. Do not add confidential or real customer data to this repository.

## Saving and Committing Changes to GitHub

Before making changes, confirm that Git is configured and create a feature branch:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

git switch -c feature/short-description
```

After updating files, review and commit your work:

```bash
git status
git diff
git add .
git diff --staged
git commit -m "Describe the change"
```

Push the branch to GitHub:

```bash
git push -u origin feature/short-description
```

The first push creates the branch on GitHub. Open the repository on GitHub, create a Pull Request from this branch into `main`, add a clear description, and request review before merging.

To use an existing `main` branch instead of creating a feature branch, make sure it is current before committing:

```bash
git switch main
git pull origin main
```

Then create a feature branch with `git switch -c feature/short-description` before continuing.

## Reference Repo

https://github.com/adnanmalik83/Graph-Fraud-Detection-AI


## Why Graph Fraud Detection?

Fraud frequently involves relationships and repeated behavioral patterns.

Examples include:

- Multiple transactions associated with the same device
- Multiple customers associated with an entity
- Repeated use of accounts or identifiers
- Connected transaction activity
- Fraud clusters within a transaction network

A graph model can use these relationships in addition to transaction-level features.
