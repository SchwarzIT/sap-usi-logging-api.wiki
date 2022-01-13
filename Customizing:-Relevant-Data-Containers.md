<!-- Links used on this page (Declaration) -->
[STRU_DOCU]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-General-Information

# Gereral Information
Table name:     /USI/BAL_LV_DATA<br />
Maintained via: SM30

Some data containers can contain large amounts of data. As you might not want to create such expensive containers, as long as everything is running smoothly, you can filter the containers by log level using table /USI/BAL_LV_DATA.

# Structure
The structure of all customizing tables has been documented in a unified format. 

The [General Information page][STRU_DOCU] explains how this documentation is to be read.

| Fieldname       | Fieldtype | Filter-Priority | Description                                           |
| --------------- | --------- | --------------- | ----------------------------------------------------- |
| CLASSNAME       | `Key`     |                 | Classname of the data container class                 |
| LOG_OBJECT      | `Filter`  | 1               | Log object                                            |
| SUB_OBJECT      | `Filter`  | 2               | Sub object                                            |
| MIN_LOG_LEVEL   | `Data`    |                 | Minimum Log-Level for the data container to be logged |

# Defaults
If no suitable customizing can be found, **NO** default values will be applied.