# UFC Fight Outcome Prediction

CMP6202 AI & Machine Learning coursework. The project predicts whether the Red-corner fighter wins a UFC fight, using only information known before the fight (physical and career statistics, and optionally betting odds). It is a binary classification task: Red win = 1, Blue win = 0.

Research questions:

1. Do pre-fight statistics beat the majority-class baseline?
2. How much do betting odds add on top of the statistics?
3. Does a random train/test split score differently from a chronological one?

## Contents

| Path | Contents |
| --- | --- |
| `UFC_fight_prediction.ipynb` | Full analysis: EDA, preprocessing, models, tuning, evaluation |
| `data/raw/ufc-master.csv` | Dataset (see below) |
| `requirements.txt` | Python libraries |

## Dataset

"Ultimate UFC dataset" by mdabbert (2024), <https://www.kaggle.com/datasets/mdabbert/ultimate-ufc-dataset> (accessed 13 October 2026). Licence: CC BY 4.0. 7,177 fights, 118 columns, 21 March 2010 to 28 March 2026.

## How to run

1. Python 3.14.2 was used. Create an environment and install the requirements: `pip install -r requirements.txt`
2. Keep the CSV at `data/raw/ufc-master.csv`.
3. Open the notebook and choose "Restart kernel and run all" (top to bottom).

All randomness uses `SEED = 42`. The test set is a chronological split (the latest 20% of fights) and is only used for final reporting.

## Main results

On the chronological test set (1,434 fights), the tuned models reach about 0.61 to 0.62 balanced accuracy against 0.50 for the majority baseline, but betting odds alone do better, and the statistics add little on top of them.
