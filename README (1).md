# Automated Tennis Match Decision Using Weather Data

## Project Overview

This project explores how weather conditions can be used to predict
whether tennis should be played. A binary classification approach is
implemented using **TensorFlow/Keras neural networks**.

The notebook prepares weather-related input variables, trains and
evaluates **40 neural network model configurations**, and compares their
performance to identify models that perform best on the training and
testing datasets.

## Project Objectives

-   Explore the relationship between weather conditions and the decision
    to play tennis.
-   Prepare and encode categorical weather variables for machine
    learning.
-   Build and train multiple neural network architectures.
-   Compare model performance using training and testing accuracy and
    loss.
-   Identify the best- and worst-performing models based on the
    evaluation results.

## Dataset

The notebook loads a CSV file named `playtennis.csv`.

The expected variables are:

  -----------------------------------------------------------------------
  Variable                            Description
  ----------------------------------- -----------------------------------
  `Outlook`                           Weather outlook (e.g. Sunny,
                                      Overcast, Rain)

  `Temperature`                       Temperature category (e.g. Hot,
                                      Mild, Cool)

  `Humidity`                          Humidity condition (e.g. Normal,
                                      High)

  `Wind`                              Wind condition (e.g. Weak, Strong)

  `PlayTennis`                        Target variable indicating whether
                                      tennis is played (Yes/No)
  -----------------------------------------------------------------------

The four weather variables are used as model inputs. `PlayTennis` is the
binary target variable.

**Dataset requirement:** The `playtennis.csv` file is referenced by the
notebook but is not included with the uploaded notebook. Add the dataset
to the repository before running the notebook, or update the
data-loading path to match its location. Make sure you have permission
to share the dataset.

## Methodology

### 1. Data loading and preprocessing

The notebook uses Pandas to load the CSV dataset and converts
categorical values into numeric representations. The target is encoded
as `No = 0` and `Yes = 1`.

The input features are: - Outlook - Temperature - Humidity - Wind

### 2. Train-test split

The data is split into training and testing sets using
`train_test_split`:

-   Training set: 70%
-   Testing set: 30%
-   Random state: 42

### 3. Neural network modelling

The notebook defines and compares **40 neural network models** using
TensorFlow/Keras. The model configurations vary in their: - Number of
hidden layers - Number of neurons - Activation functions, including
ReLU, sigmoid, tanh and softmax - Optimizer settings, including Adam and
SGD

The models are trained for 50 epochs with a batch size of 1, using
binary cross-entropy as the loss function and accuracy as an evaluation
metric.

### 4. Model evaluation and comparison

The notebook evaluates the models on the training and testing data. It
identifies the highest- and lowest-performing models and inspects their
architectures and performance.

## Technologies and Libraries

-   Python
-   Google Colab / Jupyter Notebook
-   TensorFlow and Keras
-   Pandas
-   NumPy
-   Scikit-learn
-   Matplotlib
-   Seaborn

## How to Run the Project

1.  Clone or download this repository.
2.  Make sure `playtennis.csv` is available in the notebook's working
    directory.
3.  Open `Automated_Tennis_Match_Decision_Using_Weather_Data.ipynb` in
    Google Colab or Jupyter Notebook.
4.  If using Google Colab, upload `playtennis.csv` to the session or
    mount Google Drive and update the file path.
5.  Run the notebook cells in order to preprocess the data, train the
    models and review the evaluation results.

## Repository Structure

``` text
.
├── README.md
├── Automated_Tennis_Match_Decision_Using_Weather_Data.ipynb
└── playtennis.csv
```

## Notes and Limitations

-   The notebook's prediction task is to classify the `PlayTennis`
    outcome from the supplied weather features. It does not forecast
    actual professional tennis match results.
-   Model performance depends on the dataset, preprocessing, train-test
    split and model configuration.
-   The notebook contains exploratory model comparisons. Results should
    be interpreted carefully, particularly when comparing many
    architectures on a relatively small dataset.
-   Some model configurations use a one-unit softmax output layer. For
    binary classification, a sigmoid output is generally more
    appropriate; review the model architecture before treating the
    results as a final model.
-   The notebook expects `playtennis.csv`; the CSV was not part of the
    uploaded notebook file.

## Project File

The main project notebook is
`Automated_Tennis_Match_Decision_Using_Weather_Data.ipynb`.
