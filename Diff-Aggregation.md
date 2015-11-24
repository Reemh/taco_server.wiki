# Defining the bin
To decide how to aggregate, we can specify how many bins we want as the result of diff.
The possible values are: 

| Value    | Meaning                                                                                                                                             |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| Negative | So far this has no meaning, it could be reserved for special cases.                                                                                 |
| 0        | Get the most detailed representation of the diff heatmap.                                                                                           |
| 1        | Get the ratio values for the overview. (The highest level summary)                                                                                  |
| [2, X-1] | This value actually represents the number of bins in the aggregated histogram (*X* is the number of rows in the union table)                        |
| X        | Every row/column is represented by one bar in the bar plot (most detailed per one dimension) (*X* is the number of rows/columns in the union table) |
| >X       | This case can be "downcasted" to the case of X, so the extra *bins* are left empty.                                                                 |