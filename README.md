# Federated Learning for Type 1 Diabetes Glucose Prediction

A Python research project for predicting interstitial glucose concentrations in people with type 1 diabetes. The repository compares a centralized LSTM baseline with federated-learning experiments based on Flower and TensorFlow/Keras.

The model uses 12 consecutive observations and predicts glucose 6 steps ahead (approximately 30 minutes, assuming 5-minute samples). It incorporates bolus insulin, basal insulin, CGM glucose, and carbohydrate input.

> **Research use only:** This project is for research and education. It must not be used for clinical decisions or to control insulin delivery.

## Project Overview

The repository is organized as a series of experiments:

- `1.Extract and preprocess` – cleans source data, processes CGM, bolus, and basal records, merges them, and creates patient-level `final_data` files.
- `2.CentralizedTraining` – trains and evaluates a centralized two-layer LSTM model. Includes Clarke Error Grid, RMSE, MAE, Pearson correlation, and W&B integration.
- `4.FederatedTrainingMejorado` – federated training using a custom/standard Flower setup and an improved LSTM implementation.
- `6.FederatedTrainingFedAdam` – federated training with the FedAdam strategy.
- `7.FederatedTrainingQFedAvg` – federated training with the Q-FedAvg strategy.
- `8.FederatedTrainingFedMedian` – federated training using a custom median-oriented aggregation strategy.

## Model

All implementations use a shared LSTM architecture:

- Input shape: `(12, 4)`
- LSTM: 128 units with ReLU activation
- Dropout: 0.2
- LSTM: 64 units with ReLU activation
- Dropout: 0.2
- Dense output: 1 glucose value
- Optimizer: Adam
- Loss: mean squared error

## Requirements

- Python 3.9 or newer
- TensorFlow
- Flower (`flwr`)
- `flwr-datasets`
- pandas
- NumPy
- scikit-learn
- SciPy
- Matplotlib
- openpyxl
- Weights & Biases (`wandb`) for experiment tracking
- A private source dataset in Excel format

The federated experiment directories provide `pyproject.toml` files containing the main dependencies.

## Data and Privacy

The scripts expect a local dataset at paths beginning with:

```text
C:/Users/clara/Desktop/TFG/Codigo TFG/1.Extract and preprocess/final_data
```

Before running the project, update these hard-coded paths in the preprocessing and training scripts to your local dataset location. Source and processed patient records are not included in this repository.

Each processed record should contain:

- `Bolus`
- `Basal`
- `CGM(mg/dl)`
- `Carb Input`

Do not publish raw patient data or identifiable health information. Keep datasets and model artifacts in private storage.

## Preprocessing

From `1.Extract and preprocess`, run:

```bash
python main.py
```

`main.py` performs cleaning, CGM/bolus/basal processing, optional visualization, and merging for the configured patient list. The scripts generate files under `final_data/` as inputs for the training pipelines.

## Centralized Training

From `2.CentralizedTraining`, run:

```bash
python modelobueno.py
```

This script:

1. Loads patient Excel files.
2. Splits patients into training, validation, and test groups.
3. Normalizes the feature columns.
4. Builds 12-step input sequences.
5. Trains the LSTM model.
6. Saves the trained model under `modelos_finales/`.
7. Reports RMSE, MAE, Pearson correlation, and Clarke Error Grid zones.

The W&B calls require authentication and a W&B account, or they must be disabled by removing or commenting out the relevant integration code.

## Federated Training

Each federated experiment is packaged as a Flower app. From one of the federated directories, install dependencies and run the local simulation:

```bash
cd 4.FederatedTrainingMejorado
python -m pip install -e .
flwr run . local-simulation
```

For the other experiments, change to the corresponding directory:

```text
6.FederatedTrainingFedAdam
7.FederatedTrainingQFedAvg
8.FederatedTrainingFedMedian
```

The `pyproject.toml` files configure:

- Server and client applications
- Server rounds
- Local epochs
- Batch size
- Learning rate
- Number of simulated supernodes
- W&B reporting

Update the absolute data paths in `tfexample/task.py` before starting a simulation.

## Evaluated Aggregation Strategies

| Experiment | Strategy |
| --- | --- |
| Centralized | No federation; all patient data is combined |
| Improved federated training | Flower-based federated training configuration |
| FedAdam | Adaptive federated server-side optimization |
| Q-FedAvg | Fairness-oriented federated averaging |
| FedMedian | Robust coordinate-wise median aggregation |

## Evaluation

The project evaluates predictions with:

- Root mean squared error (RMSE)
- Mean absolute error (MAE)
- Pearson correlation
- Clarke Error Grid zones A-E
- Per-client and weighted-federated metrics

Clarke Error Grid Zone A is the safest region and Zone E is the least safe. Zone percentages should be interpreted as experimental model performance, not clinical accuracy evidence.

## Results and Artifacts

Training scripts may generate:

- `modelos_finales/*.keras` centralized models
- `weights/` model checkpoints
- `outputs/` federated experiment runs
- `wandb/` local W&B metadata
- plots and Clarke Error Grid figures

These artifacts should not be committed when they contain sensitive data or are specific to a local environment.

## Known Limitations

- The source dataset is not provided with the repository.
- Several scripts contain hard-coded Windows paths.
- The data split and preprocessing details may need adjustment for a new dataset.
- The federated apps use fixed client counts and experiment-specific hyperparameters.
- W&B is enabled in multiple configurations.
- Generated caches, outputs, and model weights may be present in the source tree and should be reviewed before reuse.

## Contributing

Contributions should:

1. Avoid adding identifiable patient data or credentials.
2. Replace hard-coded paths with configurable arguments or environment variables.
3. Keep experiment configuration inside `pyproject.toml` or a separate configuration file.
4. Document the data schema and reproducibility settings.
5. Add tests for preprocessing and metric calculations where possible.

## Author

Clara Fuertes Novillo
