Let's use data_clean.ipynb as the primary file for this.
### Type conversions
(_Discussion/Decisions goes here_)
### Handling missing values
* LotFrontage: median of neighborhood
* drop 'quasi-missing' columns: PoolQC, MiscFeature, Alley

### Dummifying nominal variables
* looks complete (but stresses need to filter the columns)
### Encoding ordinal variables
* looks good except I'm not sure about -1 for NA in the cases where the .txt file specifically identifies NA as meaning None.  Wouldn't 0 be better for these?
('Alley', 'BsmtQual', 'BsmtCond', 'BsmtExposure', 
         'BsmtFinType1', 'BsmtFinType2', 'FireplaceQu', 'GarageType', 
         'GarageFinish', 'GarageQual', 'GarageCond', 'PoolQC', 
         'Fence', 'MiscFeature')
### Decision on how to split into in/out of sample
