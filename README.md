# NumPy-Pandas-Scikit-Learn-Handbook
Structured hands-on Jupyter notebook covering NumPy, Pandas, and Scikit-Learn with syntax examples, sample programs, and practical applications.

Each topic in the notebook follows a consistent **4-step instructional pattern**:
1. **Concise Definition:** A line technical summary of the function or concept.
2. **Core Syntax:** Direct, minimal code illustrating parameters and expected behavior.
3. **Sample Program:** A self-contained mini-program demonstrating practical logic.
4. **Real-World Application:** Domain-grounded examples spanning telemetry analysis, cybersecurity/GNSS signal monitoring, and predictive modeling.

---

## Repository Structure

```text
numpy-pandas-sklearn-handbook/
├── NumPy_Pandas_ScikitLearn_Detailed_Handbook.ipynb   # Main executable notebook (69 verified cells)
└── README.md                                          # Project documentation
```

---

## Notebook Contents

### Part 1: NumPy (Numerical & Scientific Computing)
* **Array Fundamentals:** `np.array()`, `.shape`, `.ndim`, `.dtype`, `.size`
* **Array Initialization:** `np.zeros()`, `np.ones()`, `np.full()`, `np.eye()`
* **Sequence Generation:** `np.arange()`, `np.linspace()`
* **Shape Manipulation:** `np.reshape()`, `.flatten()`, `.T`
* **Indexing & Filtering:** Multi-dimensional slicing and boolean masking
* **Vectorized Statistics:** `np.mean()`, `np.std()`, `np.sum()`, `np.min()`, `np.max()`, `np.argmax()`
* **Array Stacking & Conditionals:** `np.vstack()`, `np.hstack()`, `np.concatenate()`, `np.where()`
* **Linear Algebra & Random Sampling:** `np.dot()`, `np.linalg.inv()`, `np.linalg.norm()`, `np.random`

### Part 2: Pandas (Data Analysis & Tabular Manipulation)
* **Core Data Structures:** `pd.Series()`, `pd.DataFrame()`
* **Exploratory Inspection:** `df.head()`, `df.tail()`, `df.info()`, `df.describe()`
* **Selection & Querying:** Label-based (`df.loc[]`), integer-based (`df.iloc[]`), and compound boolean filtering
* **Data Cleaning:** `df.isna()`, `df.fillna()`, `df.dropna()`
* **Grouping & Aggregation:** `df.groupby()` with multi-metric `.agg()`
* **Feature Engineering:** `df.apply()` and continuous binning with `pd.cut()`
* **Relational Joins & Reshaping:** `pd.merge()`, `pd.concat()`, `df.pivot_table()`

### Part 3: Scikit-Learn (Machine Learning & Predictive Modeling)
* **Dataset Splitting:** Stratified and random partitioning via `train_test_split()`
* **Feature Scaling:** `StandardScaler()`, `MinMaxScaler()`, `RobustScaler()`
* **Imputation & Encoding:** `SimpleImputer()`, `OneHotEncoder()`, `LabelEncoder()`
* **Supervised Classification:** `LogisticRegression()`, `SVC()`, `RandomForestClassifier()`
* **Supervised Regression:** `LinearRegression()`, `Ridge()`, `RandomForestRegressor()`
* **Unsupervised Learning:** Clustering with `KMeans()` and dimensionality reduction with `PCA()`
* **Model Evaluation & Pipelines:** `classification_report()`, `confusion_matrix()`, `cross_val_score()`, `GridSearchCV()`, and end-to-end `ColumnTransformer` + `Pipeline` workflows

---

## Getting Started

### Prerequisites
Ensure you have Python 3.9+ installed along with the core scientific libraries:

```bash
pip install numpy pandas scikit-learn jupyter
```

### Running the Notebook
1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/numpy-pandas-sklearn-handbook.git
   cd numpy-pandas-sklearn-handbook
   ```
2. Launch Jupyter Notebook or JupyterLab:
   ```bash
   jupyter notebook NumPy_Pandas_ScikitLearn_Detailed_Handbook.ipynb
   ```
   *(Alternatively, upload the `.ipynb` file directly to **Google Colab** to run all cells in the cloud without local setup.)*

---

## Author
**Aqsa Akram**
