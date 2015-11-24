# Diff Structure
## Detail


| Name      | Type   | Notes                                                                      |
|-----------|--------|----------------------------------------------------------------------------|
| rpos      | int    | The index of the row where the cell has changed.                           |
| row       | string | The identifier of the row where the cell has changed.                      |
| cpos      | int    | The index of the column where the cell has changed.                        |
| col       | string | The identifier of the row where the cell has changed.                      |
| diff_data | float  | In the range [-1,1], represents the normalized change value for this cell. |

## Middle


| Name  | Type   | Notes                                                                      |
|-------|--------|----------------------------------------------------------------------------|
| rpos  | int    | The index of the row where the cell has changed.                           |
| row   | string | The identifier of the row where the cell has changed.                      |
| count | int    | In the range [-1,1], represents the normalized change value for this cell. |