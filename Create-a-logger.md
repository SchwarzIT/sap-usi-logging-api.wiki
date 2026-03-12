<!-- Links used on this page (Declaration) -->
[CUST_ROOT]:      ./Customizing
[CUST_LGLV_MAIN]: ./Log-Levels
[CUST_LGLV_PROD]: ./Product-specific-Log-Level
[CUST_LGLV_USER]: ./User-specific-Log-Level
[CUST_LGLV_CLNT]: ./Client-specific-Log-Level
[CUST_SLOG_BEHA]: ./Sub-log-behavior

[CONCEPT_ROOT]:   ./Central-Concepts
[CONCEPT_ONELOG]: ./One-Log

[TRBL_SHTG_MAIN]: ./Troubleshooting
[TRBL_SHTG_NFND]: ./Log-cannot-be-found



The following call will return a log writer instance.
```ABAP
DATA(logger) = /usi/cl_bal_factory=>get_instance( )->create_new_logger( i_log_object  = 'ZMY_REPORT'
                                                                        i_sub_object  = 'DELETE_USER'
                                                                        i_external_id = i_username ).
```
# Parameters
| Name          | Mandatory?                    | Description |
| ------------- | ----------------------------- | ----------- |
| i_log_object  | yes                           | Log object  |
| i_sub_object  | Depends on <br />i_log_object | Subobject   |
| i_external_id | no                            | Should be used whenever possible to make searching for logs easier.<br /><br />Should be the technical ID  of the processed object. |

Log object and sub object are defined in transaction ``SLG0``.

Log objects may or may not have subobjects - this is up to the person customizing them. But there is a catch, one needs to know: If a log object has subobjects, using them becomes **MANDATORY**!

# Regular behavior
The method either creates a new log writer instance or returns an existing logger. The behavior depends on the customizing: [Customizing][CUST_ROOT] -> [Sub log behavior][CUST_SLOG_BEHA]

If a new logger is created and another logger already exists, the old logger will become the parent of the new one. The settings of the child logger will be partly inherited from the parent logger in that case.

| Setting | Behavior |
| ------- | -------- |
| Auto save package size| Taken from parent, if:<br /><ul><li>not zero (0 = deactivated)</li><li>Smaller value than from child logger customizing</li></ul> |
| Log Level | Highest log level (parent/child) wins. |
| Retention time in days | Highest value (parent/child) wins. |
| No early deletion | True, if parent or child do not allow an early deletion. |

When a child logger is created, trace messages will be added to both loggers and their data containers will provide a navigation between the two logs (see: [Central Concepts][CONCEPT_ROOT] -> [One Log][CONCEPT_ONELOG]).

# Error handling
Passing an invalid combination of log object and subobject will make the factory use a valid fallback instead.
The logger will still be created but with a different combination of log object and subobject.
If you cannot find your log check the troubleshooting guide (see: ([Troubleshooting][TRBL_SHTG_MAIN] -> [Log cannot be found][TRBL_SHTG_NFND]).

You might also want to check the log levels for both: the passed combination and the fallback.
* [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Product specific Log Level][CUST_LGLV_PROD]
* [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Client specific Log Level][CUST_LGLV_CLNT]
* [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [User specific Log Level][CUST_LGLV_USER]