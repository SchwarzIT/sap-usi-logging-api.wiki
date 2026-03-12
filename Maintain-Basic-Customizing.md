<!-- Links used on this page (Declaration) -->
[CUST_ROOT]:      ./Customizing
[CUST_CX_MAPPER]: ./Exception-Mappers
[CUST_LGLV_MAIN]: ./Log-Levels
[CUST_LGLV_PROD]: ./Product-specific-Log-Level
[CUST_LGLV_DCON]: ./Relevant-Data-Containers
[CUST_LGLV_RTIM]: ./Retention-Time
[CUST_SLOG_BEHA]: ./Sub-log-behavior



This document contains the default customizing, that should be maintained once after installing the API.<br />
All tables are maintained via transaction **SM30**.

Please refer to the customizing documentation, for more information on the mentioned tables.

# /USI/BAL_CX_MAP
Details: [Customizing][CUST_ROOT] -> [Exception Mappers][CUST_CX_MAPPER]
| EXCEPTION_CLASS | MAPPER_CLASS        |
| --------------- | ------------------- |
| IF_MESSAGE      | /USI/CL_BAL_EM_BASE |

# /USI/BAL_LV_LOBJ
Details: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Product specific Log Level][CUST_LGLV_PROD]
| LOG_OBJECT       | SUB_OBJECT      | LOG_LEVEL | AUTO_SAVE_PACKAGE_SIZE |
| ---------------- | --------------- | --------- | ---------------------- |
| /USI/BAL         | WRONG_API_CALLS | 0         | 0                      |
| /USI/BAL_DEMO_01 |                 | 0         | 0                      |
| /USI/BAL_DEMO_02 |                 | 0         | 0                      |
|                  |                 | 0         | 0                      |

# /USI/BAL_LV_DATA
Details: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Relevant Data containers][CUST_LGLV_DCON]
| CLASSNAME                      | LOG_OBJECT | SUB_OBJECT | MIN_LOG_LEVEL |
| ------------------------------ | ---------- | ---------- | ------------- |
| /USI/CL_BAL_DC_RETCODE_AND_MSG |            |            | 1             |
| /USI/CL_BAL_DC_SRC_POS_CALLER  |            |            | 1             |
| /USI/CL_BAL_DC_CHILD_LOG       |            |            | 1             |
| /USI/CL_BAL_DC_PARENT_LOG      |            |            | 1             |
| /USI/CL_BAL_DC_SRC_POS_CX      |            |            | 1             |
| /USI/CL_BAL_DC_CALLSTACK       |            |            | 6             |
| /USI/CL_BAL_DC_HTML            |            |            | 6             |
| /USI/CL_BAL_DC_ITAB            |            |            | 6             |
| /USI/CL_BAL_DC_JSON            |            |            | 6             |
| /USI/CL_BAL_DC_STRUCTURE       |            |            | 6             |
| /USI/CL_BAL_DC_XML             |            |            | 6             |

# /USI/BAL_LV_RTIM
Details: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Retention time][CUST_LGLV_RTIM]
| LOG_LEVEL | LOG_OBJECT | SUB_OBJECT | RETENTION_TIME | NO_EARLY_DELETE |
| --------- | ---------- | ---------- | -------------- | --------------- |
| 1         |            |            | 14             |                 |
| 2         |            |            | 14             |                 |
| 3         |            |            | 14             |                 |
| 4         |            |            | 14             |                 |
| 5         |            |            | 14             |                 |
| 6         |            |            | 7              |                 |

# /USI/BAL_SL_BEHA
Details: [Customizing][CUST_ROOT] -> [Sub log behavior][CUST_SLOG_BEHA]
| LOG_OBJECT | SUB_OBJECT | BEHAVIOR |
| ---------- | ---------- | -------- |
|            |            | 0        |