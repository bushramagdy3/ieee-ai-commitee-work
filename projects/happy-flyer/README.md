# Happy Flyer

Happy Flyer uses airline passenger survey data to predict whether a passenger is satisfied with their flight. The project compares three classification models: logistic regression, a decision tree, and a random forest.

The notebook prepares the data, trains and tests each model, and displays a confusion matrix for each one. It also compares the models' predictions, accuracy, and precision on the same test set. In the results, `1` means satisfied and `0` means dissatisfied.

## Project files

- `airsats.ipynb` — data preparation, model training, and evaluation.
- `Invistico_Airline.csv` — passenger survey data used by the notebook.
- `requirements.txt` — Python dependencies.

The data is the [Invistico Airline passenger satisfaction dataset](https://github.com/pReshmaps/AirlinePassengerSatisfaction/blob/main/Invistico_Airline.csv). Keep the CSV in the same folder as the notebook.

## How to run

The project was tested with Python 3.14. You will also need [Visual Studio Code](https://code.visualstudio.com/) with the Python and Jupyter extensions.

1. Open the project folder in VS Code and open a terminal in that folder.
2. Create a virtual environment and install the dependencies:

   **Windows (PowerShell)**

   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

   **macOS or Linux**

   ```bash
   python3.14 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```

3. Open `airsats.ipynb` in VS Code.
4. Use **Select Kernel** at the top of the notebook to select the Python environment in `.venv`.
5. Select **Run All** to run the notebook from top to bottom.

## How it works

The notebook removes records with missing arrival delays, duplicate records, and passengers under 13, prepares categorical and rating fields, and splits the data into training and test sets. It calculates delay clipping limits and fills missing ratings using the training data. Logistic regression uses scaled copies of the features; the tree models use the unscaled features.

The final section compares each model's predicted satisfaction with the actual value. Accuracy is the percentage of all predictions that are correct. Precision is the percentage of predictions marked satisfied that are actually satisfied.

## Results

The models were evaluated on the same test set of 24,944 passengers.

| Model | Accuracy | Precision |
| --- | ---: | ---: |
| Logistic regression | 85.23% | 85.69% |
| Decision tree | 92.90% | 93.36% |
| Random forest | 92.37% | 92.65% |

Precision measures how often a prediction of satisfied was correct. The notebook also shows each model's confusion matrix and its predictions alongside the actual values.

### Legroom and delay importance

Permutation importance measures how much each model's accuracy changes when a feature is shuffled. The scores below are multiplied by 1,000: a score of 10 means about 10 fewer correct predictions per 1,000 passengers on average.

| Model | Legroom | Departure delay | Arrival delay |
| --- | ---: | ---: | ---: |
| Logistic regression | 3.56 | -0.02 | 2.51 |
| Decision tree | 7.17 | 1.07 | 0.27 |
| Random forest | 4.52 | 0.71 | 0.97 |

Legroom had a higher importance score than either departure or arrival delay individually in all three models. The small negative departure-delay score for logistic regression means accuracy increased slightly when that feature was shuffled. These scores describe what the models relied on for prediction; they do not establish what causes passenger satisfaction.
