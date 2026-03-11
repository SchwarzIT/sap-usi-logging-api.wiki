<!-- Links used on this page (Declaration) -->
[CUST_GENE_INFO]: ./General-Information

Table name:     ``/USI/BAL_SL_BEHA``<br />
Maintained via: ``SM30``

Originally, the API implemented a Singleton pattern. As long as the logger was not explicitly destroyed by its owner, the factory always returned this same logger. This was deliberately implemented to simplify support. For example, if a BAdI is executed in the context of the main application and problems within the BAdI affect the main application's behavior, the log messages from the BAdI are needed for supporting the main application. The Singleton pattern enforced the reuse of the existing logger within the BAdI to prevent a fragmentation of the log.

Later, the API was enhanced to allow multiple logger instances to exist simultaneously. In this case, the logs were linked via trace messages, which provided a navigation between the logs.

As the change was not universally accepted, the behavior was made configurable through this customizing table.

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