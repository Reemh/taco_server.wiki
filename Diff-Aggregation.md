# Defining the bin
To decide how to aggregate, we can specify how many bins we want as the result of diff.
The possible values are: 

| Value    | Meaning                                                                                                                                             |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| < -1     | So far this has no meaning, it could be reserved for special cases.                                                                                 |
| -1       | Get the total ratio values separated once for rows and once for columns. (See 1)                                                                              |
| 0        | Get the most detailed representation of the diff heatmap.                                                                                           |
| 1        | Get the ratio values for the overview. (The highest level summary)                                                                                  |
| [2, X-1] | This value actually represents the number of bins in the aggregated histogram (*X* is the number of rows in the union table)                        |
| X        | Every row/column is represented by one bar in the bar plot (most detailed per one dimension) (*X* is the number of rows/columns in the union table) |
| > X      | This case can be "downcasted" to the case of X, so the extra *bins* are left empty.                                                                 |



# Diff Result Structure
The server returns an object containing the following lists (see next table).

| Field | Type  | Meaning                                         |
|-------|-------|-------------------------------------------------|
| rows  | list  | The list of objects of diff per entity for rows |
| cols  | list  | The list of objects of diff per entity for cols |

## Diff per Entity (Row/Column)
The server returns a list of objects for as follows (version 0.2):

| Field | Type   | Meaning                                                                                                                                                                    |
|-------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ratio | object | Contains the ratios for this row (see bellow for the structure of this object)                                                                                             |
| id    | string | The identifier for this row                                                                                                                                                |
| pos   | int    | Contains the position of this id (position of bar relative to the whole table). This is most useful when we don't send one object per row but rather only the diff values. |


## The Ratios Object
It's the summary of diff per table, sub-table, and entity (row/column). Each value is in the range [0,1].

| Field    | Type  | Meaning                                                                                      |
|----------|-------|----------------------------------------------------------------------------------------------|
| no_ratio | float | The percentage of no changed cells in the table.                                             |
| a_ratio  | float | The percentage of added cells cells in the table. It is 1 in case the ratio is per entity.   |
| d_ratio  | float | The percentage of deleted cells cells in the table. It is 1 in case the ratio is per entity. |
| c_ratio  | float | The percentage of content changed cells in the table.                                        |

