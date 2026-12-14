# Written Order and Logical Order

| Written order | Logical order |
|---|---|
| **SELECT** | **FROM** |
| **FROM** | **WHERE** |
| **WHERE** | **GROUP BY** |
| **GROUP BY** | **HAVING** |
| **HAVING** | **SELECT** |
| **ORDER BY** | **ORDER BY** |

**JOIN is part of FROM.**

**AVG(), SUM() and COUNT() operate on groups formed by GROUP BY.**

DISTINCT is applied to the selected result; LIMIT restricts the final result after sorting, if specified.

The physical execution order is determined by the database optimiser. The table shows the simplified logical processing order.
