<!-- Links used on this page (Declaration) -->
[DEP_AC]: https://github.com/SchwarzIT/sap-usi-authority-check
[DEP_CX]: https://github.com/SchwarzIT/sap-usi-exception

The logging API is using the following components.
| Used Component            | Required Version | Description                                                 |
| ------------------------- | ---------------- | ----------------------------------------------------------- |
| [Authority Check][DEP_AC] | 1 or higher      | Class /USI/CL_AUTH is used for authority checks in reports. |
| [USI Exception][DEP_CX]   | 1 or higher      | The exception classes of the logging API are inheriting from /USI/CX_EXCEPTION.<br />The data container interface (/USI/IF_BAL_DATA_CONTAINER) wraps the interface /USI/IF_EXCEPTION_DETAILS. |

Please ensure that these components are installed in your system before importing the logging API.