# Dependencies
The logging API is using the following components.
| Used Component            | Required Version | Description                                                 |
| ------------------------- | ---------------- | ----------------------------------------------------------- |
| [Authority Check][AC_URL] | 1 or higher      | Class /USI/CL_AUTH is used for authority checks in reports. |
| [USI Exception][CX_URL]   | 1 or higher      | The exception classes of the logging API are inheriting from /USI/CX_EXCEPTION.<br />The data container interface (/USI/IF_BAL_DATA_CONTAINER) wraps the interface /USI/IF_EXCEPTION_DETAILS. |

[AC_URL]: https://github.com/SchwarzIT/sap-usi-authority-check
[CX_URL]: https://github.com/SchwarzIT/sap-usi-exception

Please ensure that these components are installed in your system before importing the logging API.