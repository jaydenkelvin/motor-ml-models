# Motor health prediction: servo and stepper motors

Regression models that predict a motor’s `HealthPercent` from a commanded input and healthy and faulty readings (position or angle, current, temperature, vibration, settling time) and their differences.

## Background
This project comes from a research mentorship with my professor and the DSN machine learning program.

## Models
Ridge Regression, Random Forest, XGBoost and CatBoost, each trained on both motor types.

## Data
100 rows per motor type, split 70% training and 30% testing (`random_state=42`).

- Servo: `data/servo_motor_dataset.csv`
- Stepper: `data/stepper_motor_dataset_100rows.xlsx`

## Test set results

| Model | Servo R² | Servo MAE | Stepper R² | Stepper MAE |
|---|---|---|---|---|
| Ridge | 0.976 | 2.32 | 0.969 | 1.39 |
| Random Forest | 0.972* | 2.63* | 0.965 | 1.52 |
| XGBoost | 0.949 | 3.61 | 0.949 | 1.97 |
| CatBoost | 0.936 | 3.79 | 0.943 | 1.88 |

MAE is in health percentage points.

\* The servo Random Forest uses 6 features (`CmdAngle` and the five differences), while the other servo models use all 16, so it is not a like-for-like comparison.

## Limitations
- The datasets are small, so small gaps between models may not be meaningful.
- Cross-validation was run on the full data in some notebooks and on the training set in others, so those scores are not compared here.
- In the stepper Ridge notebook, scaling happens before the train/test split, which lets test data influence preprocessing.

## Running the notebooks
The notebooks were written in Google Colab and load data from `/content/drive/MyDrive/`. To run them, upload the files in `data/` to your Drive or change the path.
