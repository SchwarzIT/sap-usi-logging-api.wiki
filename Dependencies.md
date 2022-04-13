<!-- Links used on this page (Declaration) -->
[DEP_AC]:        https://github.com/SchwarzIT/sap-usi-authority-check
[DEP_CX]:        https://github.com/SchwarzIT/sap-usi-exception
[DEP_AC_V1.0.0]: https://github.com/SchwarzIT/sap-usi-authority-check/releases/tag/v1.0.0
[DEP_CX_V1.0.0]: https://github.com/SchwarzIT/sap-usi-exception/releases/tag/v1.0.0


The logging API is using the following components.
| Used Component            | Required Version | Description                                                 |
| ------------------------- | ---------------- | ----------------------------------------------------------- |
| [Authority Check][DEP_AC] | [v1.0.0][DEP_AC_V1.0.0] or higher | Class /USI/CL_AUTH is used for authority checks in reports. |
| [USI Exception][DEP_CX]   | [v1.0.0][DEP_CX_V1.0.0] or higher | The exception classes of the logging API are inheriting from /USI/CX_EXCEPTION.<br />The data container interface (/USI/IF_BAL_DATA_CONTAINER) wraps the interface /USI/IF_EXCEPTION_DETAILS. |

Please ensure that these components are installed in your system before importing the logging API.

# How to pick the right version
## Latest version
Systems with version 7.31 or higher should always use the latest version (src folder of the repository). That version is backwards compatible with all previous versions.

## Releases
The linked releases (v1.0.0) contain the latest versions that were still tested on SAP Netweaver 7.0. They should only be used if issues occur while cloning the latest version (src folder) and the system has a version lower than 7.31.

In the past, we tested the backwards compatibility of new versions on an SAP Netweaver 7.0 system. Now that our last 7.0 system has been shut down, subsequent versions will be tested on a 7.31 system. That is why we cannot ensure that new versions do not use language features introduced after 7.0.

The latest version **MIGHT(!)** work on older SAP releases as well, but we cannot test that anymore.