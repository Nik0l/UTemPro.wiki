Before merging all the features, a label for prediction is created:

``CreateTimeLabels()``

Then merging the features is done using `pandas` - features, stored in csv files, are imported into _DataFrames_ and then merged into one csv file:

``MergeAll()``

The third step is to keep only the features required for machine learning:

``result = prepareForML(df)``

Finally, the data is normalized:

``df_norm = normalize(df)``

The result of the last step - the DataFrame ``df_norm`` is saved to a csv and then used for predictions.

[Back](https://github.com/Nik0l/UTemPro/wiki/Instruction)
