Let's use Dan's data_clean.ipynb as the primary file for this.

### Handling missing values
* LotFrontage: median of neighborhood
* drop 'quasi-missing' columns: PoolQC, MiscFeature, Alley
* still have 8 missing in MasVnrArea and 81 in GarageYrBlt 81
* * I notice that the 8 missing in MasVnrArea correspond to NAs in MasVnrTyp so I suggest filling with 0s

* * I suspect that GarageYrBlt missings mean no garage.  Pragmatically I think it might be good to default these to the year the house was built ('YearBuilt') rather than 0 to avoid creating a very wide range for the values
* It doesn't look like the full clean got done on the test set.  'PoolQC', 'MiscFeature' and 'Alley' all show up and LotFrontage has NaNs.
* Other cols with NaN in the test set are: MSZoning 4, Exterior1st 1, Exterior2nd 1, MasVnrType 16, MasVnrArea 15, BsmtFinSF1 1, BsmtFinSF2 1, BsmtUnfSF 1, TotalBsmtSF 1, BsmtFullBath 2, BsmtHalfBath 2, GarageType 76, GarageYrBlt 78, GarageCars 1, GarageArea 1, SaleType 1
* * for ones which we handle in train, clearly we handle the same way here
* * for others I suggest we just fill with zeros

### Dummifying nominal variables
* I think it's going to be easier to *not* dummify the nominal variables in the base files (e.g. train_cleaned.csv) but instead do the dummification on the fly when we're modeling.  The reason I think this is because it's going to be much harder to do things like selecting columns from the much wider dataset that results from dummification. (e.g. if we want to drop the Neighborhood feature we need to drop 27 columns ...)  Also, thanks to pd.get_dummies() it's super easy to do the dummification when you need it.
### Encoding ordinal variables
* looks good except I'm not sure about -1 for NA in the cases where the .txt file specifically identifies NA as meaning None.  Wouldn't 0 be better for these?
('Alley', 'BsmtQual', 'BsmtCond', 'BsmtExposure', 
         'BsmtFinType1', 'BsmtFinType2', 'FireplaceQu', 'GarageType', 
         'GarageFinish', 'GarageQual', 'GarageCond', 'PoolQC', 
         'Fence', 'MiscFeature')
### Decision on how to split into in/out of sample
* there is some 'nearness' in the way the data's ordered.  I got better OOS results by shuffling the whole dataframe before doing anything else
