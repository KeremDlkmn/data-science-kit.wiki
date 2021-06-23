# Data Operations

In addition to operations such as finding and filling missing data, outlier values, encoder operations can also be performed.

# Data Operations Functions

* Missing Values
  * Is There Any NAN Values
  * Total NAN Values
  * Percentage NAN Values
  * Drop NAN Values In Row
  * Drop NAN Values In Column
  * Fill NAN Values Column
  * Fill NAN Values All Dataset
  * Fil NAN Values KNN
  * Fil NAN Values EM

* Outlier Values
  * Select Lower Outlier Values - According to the specified Column
  * Select Upper Outlier Values - According to the specified Column
  * Select All Outlier Values - According to the specified Column
  * Delete Outlier Values
  * Fill Mean Value All Outlier Values
  * Fill Suppression Method All Outlier Values
  * Local Outlier Factor
  * Local Outlier Factor Suppression Method

* Variables Standartization
  * Numerical Variables Standartization
  * Numerical Variables Normalization
  * Numerical Variables Transformation
  * Numerical Variables Binarize
  * Numerical Variables To Categorical Variables

* Encoding Operations
  * Ordinal Encoder
  * Label Encoder
  * Where Encoder
  * Onehot Encoder

## How to Reach Units of DataOperations?

It will be enough to create an object from the DataOperations, which is in the DataScienceKit class.

Import DataScienceKit module
```python
from data_science_kit import DataScienceKit

data_operations = DataScienceKit.DataOperations()
```

> The functions specified by the exploratory_data_analysis object are accessed.