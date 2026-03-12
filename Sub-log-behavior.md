<!-- Links used on this page (Declaration) -->
[CUST_ROOT]:        ./Customizing
[CUST_GENE_INFO]:   ./General-Information
[CUST_LGLV_MAIN]:   ./Log-Levels
[CUST_LGLV_DCON]:   ./Relevant-Data-Containers
[INST_ROOT]:        ./Installation-Guide
[INST_CUST]:        ./Maintain-Basic-Customizing#usibal_lv_data
[CONCEPT_ONELOG]:   ./One-Log
[GET_STARTED_CREA]: ./Create-a-logger

Table name:     ``/USI/BAL_SL_BEHA``<br />
Maintained via: ``SM30``

Generally, the API prevents log fragmentation to simplify support. The underlying concept is explained [here][CONCEPT_ONELOG].

Log fragmentation can be prevented in different ways:
- **Reuse**: A log writer, once created, can be reused everywhere so that all API consumers write to the same log.
- **Linking**: Each consumer creates its own log writer, and the logs are linked via trace messages that allow navigation between them.

The desired behavior for each log object and sub-object can be configured in this table.

The settings are evaluated whenever a [new log writer][GET_STARTED_CREA] is requested from the factory.

# Structure
The structure of all customizing tables has been documented in a unified format. 

[General Information][CUST_GENE_INFO] explains how this documentation is to be read.

| Fieldname  | Fieldtype | Filter-Priority | Description      |
| ---------- | --------- | --------------- | ---------------- |
| LOG_OBJECT | `Filter`  | 1               | Log object       |
| SUB_OBJECT | `Filter`  | 2               | Sub object       |
| BEHAVIOR   | `Data`    |                 | Desired behavior |

# Available behaviors
Currently four different behaviors are available.

| Technical value | Short Description                                      | Creates new logger, if   |
| --------------- | ------------------------------------------------------ | ------------------------ |
| 0               | Create new logger                                      | ALWAYS                   |
| 3               | Reuse existing logger, if Log Object & Subobject match | No logger existed before or the previously created logger has a different combination of Log-Object and Subobject |
| 6               | Reuse existing logger, if Log Object matches           | No logger existed before or the previously created logger has a different Log-Object |
| 9               | Reuse existing logger                                  | No logger existed before |

# Dependencies
Linking logs via trace messages will only work, if the data containers ``/USI/CL_BAL_DC_PARENT_LOG`` and ``/USI/CL_BAL_DC_CHILD_LOG`` are relevant on log level 1!

A description of that customizing can be found here:<br />
[Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Relevant Data containers][CUST_LGLV_DCON]

The recommended settings can be taken from the installation guide.<br />
[Installation Guide][INST_ROOT] -> [Maintain Basic Customizing][INST_CUST]

# Defaults
If no suitable customizing can be found, the following default values will be applied.
| Fieldname | Default               |
| --------- | --------------------- |
| BEHAVIOR  | 0 (Create new logger) |