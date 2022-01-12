# Gereral Information
Table name:     /USI/BAL_LV_USER<br />
Maintained via: SM30

If the [product-specific logger settings][LINK_PRODUCT_LOG_LEVEL] are not producing a log, that is verbose enough to analyze an issue, they can be overwritten as a current setting.

You can change these settings directly in the productive system.

# Structure
| Fieldname  | Fieldtype | Filter-Priority | Description                                                                                        |
| ---------- | --------- | --------------- | -------------------------------------------------------------------------------------------------- |
| MANDT      | `Key`     |                 | Client                                                                                             |
| UNAME      | `Key`     |                 | User affected by the issue to analyze                                                              |
| ENDDA      | `Key`     |                 | Expiration date of the entry. Only entries having an ENDDA LE SY-DATUM will be considered.         |
| LOG_OBJECT | `Filter`  | 1               | Log object                                                                                         |
| SUB_OBJECT | `Filter`  | 2               | Sub object                                                                                         |
| LOG_LEVEL  | `Data`    |                 | Assigned Log-Level                                                                                 |
| AUTO_SAVE  | `Data`    |                 | ABAP_TRUE: Overwrite [/USI/BAL_LV_LOBJ-AUTO_SAVE_PACKAGE_SIZE][LINK_PRODUCT_LOG_LEVEL] with 1      |

# Defaults
If no suitable customizing can be found, the following default values will be applied.
| Fieldname | Default                                                                             |
| --------- | ----------------------------------------------------------------------------------- |
| LOG_LEVEL | 0 (Log completely deactivated)                                                      |
| AUTO_SAVE | ABAP_FALSE (Keep [/USI/BAL_LV_LOBJ-AUTO_SAVE_PACKAGE_SIZE][LINK_PRODUCT_LOG_LEVEL]) |

[LINK_PRODUCT_LOG_LEVEL]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Product-specific-Log-Level