<!-- Links used on this page (Declaration) -->
[EMAP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Exception-Mappers
[LOBJ]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Product-specific-Log-Level
[DATA]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Relevant-Data-Containers
[RTIM]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Retention-Time

# Purpose
This document contains the default customizing, that should be maintained once after installing the API.<br />
All tables are maintained via transaction **SM30**.

Please refer to the customizing documentation, for more information on the mentioned tables.

# [/USI/BAL_CX_MAP][EMAP]
| EXCEPTION_CLASS | MAPPER_CLASS        |
| --------------- | ------------------- |
| IF_MESSAGE      | /USI/CL_BAL_EM_BASE |

# [/USI/BAL_LV_LOBJ][LOBJ]
| LOG_OBJECT       | SUB_OBJECT      | LOG_LEVEL | AUTO_SAVE_PACKAGE_SIZE |
| ---------------- | --------------- | --------- | ---------------------- |
| /USI/BAL         | WRONG_API_CALLS | 0         | 0                      |
| /USI/BAL_DEMO_01 |                 | 0         | 0                      |
| /USI/BAL_DEMO_02 |                 | 0         | 0                      |
|                  |                 | 0         | 0                      |

# [/USI/BAL_LV_DATA][DATA]
| CLASSNAME                      | LOG_OBJECT | SUB_OBJECT | MIN_LOG_LEVEL |
| ------------------------------ | ---------- | ---------- | ------------- |
| /USI/CL_BAL_DC_RETCODE_AND_MSG |            |            | 1             |
| /USI/CL_BAL_DC_SRC_POS_CALLER  |            |            | 1             |
| /USI/CL_BAL_DC_SRC_POS_CX      |            |            | 1             |
| /USI/CL_BAL_DC_CALLSTACK       |            |            | 6             |
| /USI/CL_BAL_DC_HTML            |            |            | 6             |
| /USI/CL_BAL_DC_ITAB            |            |            | 6             |

# [/USI/BAL_LV_RTIM][RTIM]
| LOG_LEVEL | LOG_OBJECT | SUB_OBJECT | RETENTION_TIME | NO_EARLY_DELETE |
| --------- | ---------- | ---------- | -------------- | --------------- |
| 1         |            |            | 14             |                 |
| 2         |            |            | 14             |                 |
| 3         |            |            | 14             |                 |
| 4         |            |            | 14             |                 |
| 5         |            |            | 14             |                 |
| 6         |            |            | 7              |                 |