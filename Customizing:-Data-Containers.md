# Gereral Information
Table name:     /USI/BAL_LV_DATA<br />
Maintained via: SM30

Some data containers can contain large amounts of data. As you might not want to create such expensive containers, as long as everything is running smoothly, you can filter the containers by log level using table /USI/BAL_LV_DATA.

# Structure
| Fieldname       | Fieldtype | Filter-Priority | Description                                           |
| --------------- | --------- | --------------- | ----------------------------------------------------- |
| CLASSNAME       | `Key`     |                 | Classname of the data container class                 |
| LOG_OBJECT      | `Filter`  | 1               | Log object                                            |
| SUB_OBJECT      | `Filter`  | 2               | Sub object                                            |
| MIN_LOG_LEVEL   | `Data`    |                 | Minimum Log-Level for the data container to be logged |

# Defaults
If no suitable customizing can be found, **NO** default values will be applied.