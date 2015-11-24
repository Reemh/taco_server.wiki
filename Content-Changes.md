# Diff Structure
## Detail
The server returns a list of objects. Each object contains:

| Name      | Type   | Notes                                                                      |
|-----------|--------|----------------------------------------------------------------------------|
| rpos      | int    | The index of the row where the cell has changed.                           |
| row       | string | The identifier of the row where the cell has changed.                      |
| cpos      | int    | The index of the column where the cell has changed.                        |
| col       | string | The identifier of the row where the cell has changed.                      |
| diff_data | float  | In the range [-1,1], represents the normalized change value for this cell. |

Note that the position in the detail is relative to the union table.

## Middle
The server (should) return a list of objects, each object represent the aggregated bar (bin) that contains the summary of the detailed diff from multiple rows/columns.

| Name  | Type   | Notes                                                                           |
|-------|--------|---------------------------------------------------------------------------------|
| pos   | int    | The index of the bin of the histogram                                           |
| id    | string | The identifier of the row/column where the cell has changed. *e.g. "row5-row10"* |
| count | int    | >=0, represents count of changed cell in this range change value for this cell. |

Note that we don't consider the values of change `diff_data` but we rather just count it, so we don't distinguish between small and large values there. Everything is counted the same way.