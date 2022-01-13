<!-- Links used on this page (Declaration) -->
[ENHO_CXMP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enhancements:-Exception-Mappers
[ENHO_DCON]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enhancements:-Data-Containers

# Solution prefix
The solution specific prefix for the API is "BAL" (Basis application log).

Please ensure, that you are using this prefix in the name of every new object you create.

# Prefixes for classnames
The API has an internal naming convention for classes that shall add a little more structure.

When enhancing the API please ensure, that you stick to this convention. This is especially important, if the classes are used externally like e.g. the data containers. A unified naming convention will make it a lot easier for the users to find the classes, they are looking for.

| Class Type                            | Package                    | External reuse | Prefix              | Description                          |
| ------------------------------------- | -------------------------- | -------------- | ------------------- | ------------------------------------ |
| [Data containers][ENHO_DCON]          | /USI/BAL_DATA_CONTAINERS   | Yes (all)      | /USI/CL_BAL_DC_*    | Detail data for log messages         |
| Text containers                       | /USI/BAL_TEXT_CONTAINERS   | Yes (all)      | /USI/CL_BAL_TC_*    | Labels for data containers           |
| Enumeration classes                   | /USI/BAL_ENUM              | Yes (some)     | /USI/CL_BAL_ENUM_*  | Constants used by the API            |
| Customizing-DAO-Classes               | /USI/BAL_CUST_DAO          | No             | /USI/CL_BAL_CD_*    | Physical access to cust. tables      |
| Customizing-Evaluation-Classes        | /USI/BAL_CUST_EVALUATION   | No             | /USI/CL_BAL_CE_*    | Find most important cust. entry      |
| [Exception mapper classes][ENHO_CXMP] | /USI/BAL_EXCEPTION_MAPPERS | No             | /USI/CL_BAL_EM_*    | Extract exception data while logging |
| Global test classes                   | /USI/BAL_UNIT_TEST         | No             | /USI/CL_BAL_AUNIT_* | Helper classes for unit tests        |
