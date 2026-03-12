<!-- Links used on this page (Declaration) -->
[CUST_GENE_INFO]: ./General-Information

Table name:     ``/USI/BAL_SL_BEHA``<br />
Maintained via: ``SM30``


# Structure
The structure of all customizing tables has been documented in a unified format. 

[General Information][CUST_GENE_INFO] explains how this documentation is to be read.

| Fieldname  | Fieldtype | Filter-Priority | Description      |
| ---------- | --------- | --------------- | ---------------- |
| LOG_OBJECT | `Filter`  | 1               | Log object       |
| SUB_OBJECT | `Filter`  | 2               | Sub object       |
| BEHAVIOR   | `Data`    |                 | Desired behavior |

# Defaults
If no suitable customizing can be found, the following default values will be applied.
| Fieldname | Default               |
| --------- | --------------------- |
| BEHAVIOR  | 0 (Create new logger) |