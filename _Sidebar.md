<!-- Links used on this page (Declaration) -->
[HOME]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki

[INST_DEPE]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Installation-Guide%3A-Dependencies
[INST_DELE]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Installation-Guide%3A-Integrate-deletion-logic
[INST_JOBS]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Installation-Guide%3A-Schedule-periodic-jobs
[INST_CUST]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Installation-Guide%3A-Maintain-Basic-Customizing

[CUST_GENE_INFO]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-General-Information
[CUST_CX_MAPPER]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Exception-Mappers
[CUST_LGLV_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Log-Levels
[CUST_LGLV_PROD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Product-specific-Log-Level
[CUST_LGLV_USER]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-User-specific-Log-Level
[CUST_LGLV_DCON]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Relevant-Data-Containers
[CUST_LGLV_RTIM]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Retention-Time

[CONCEPT_ONELOG]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts:-One-Log
[CONCEPT_OWNRSP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Loggers-have-owners
[CONCEPT_EXCEPT]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts:-Exceptions
[CONCEPT_ASSERT]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts:-Assertions

[BEST_PRAC_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices
[BEST_PRAC_PRIV]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Leave-private-components-alone
[BEST_PRAC_USEC]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Log-based-on-use-cases
[BEST_PRAC_MESS]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Avoid-messages-in-business-logic
[BEST_PRAC_LWYR]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Log-exceptions-where-you-raise-them
[BEST_PRAC_OTBD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Only-log-temporary-errors-by-default

[GET_STARTED_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Getting-started
[GET_STARTED_CUST]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Project-specific-customizing
[GET_STARTED_CREA]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Create-a-logger
[GET_STARTED_GLGR]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Get-existing-logger
[GET_STARTED_CLAI]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Claim-ownership
[GET_STARTED_ADDM]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Add-messages
[GET_STARTED_SAVE]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Save-the-log
[GET_STARTED_FREE]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Destroy-the-log

[TRBL_SHTG_MAIN]: Troubleshooting
[TRBL_SHTG_NFND]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Troubleshooting:-Log-cannot-be-found
[TRBL_SHTG_DEBU]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Troubleshooting:-Enter-Debug-Mode

[ENHO_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enhancements
[ENHO_CXMP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enhancements:-Exception-Mappers
[ENHO_DCON]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enhancements:-Data-Containers

[NAMING]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Naming-conventions

<!-- Navigation structure -->
[HOME][HOME]

<details><summary>[[Installation Guide|Installation-Guide]]</summary>

* [Dependencies][INST_DEPE]
* [Integrate deletion logic][INST_DELE]
* [Schedule periodic jobs][INST_JOBS]
* [Maintain Basic Customizing][INST_CUST]
</details>

<details><summary>[[Customizing|Customizing]]</summary>

* [General Information][CUST_GENE_INFO]
* [Exception Mappers][CUST_CX_MAPPER]
* [Log Levels][CUST_LGLV_MAIN]
  * [Product-specific Log Level][CUST_LGLV_PROD]
  * [User-specific Log Level][CUST_LGLV_USER]
  * [Relevant Data containers][CUST_LGLV_DCON]
  * [Retention time][CUST_LGLV_RTIM]
</details>

<details><summary>[[Central Concepts|Central-Concepts]]</summary>

* [One Log][CONCEPT_ONELOG]
* [Loggers have owners][CONCEPT_OWNRSP]
* [Exceptions][CONCEPT_EXCEPT]
* [Assertions][CONCEPT_ASSERT]
</details>

<details><summary>[[Functional Documentation|Functional-Documentation]]</summary>

* [Best Practices][BEST_PRAC_MAIN]
  * [Leave private components alone][BEST_PRAC_PRIV]
  * [Log based on use cases][BEST_PRAC_USEC]
  * [Only log temporary errors by default][BEST_PRAC_OTBD]
  * [Avoid messages in business logic][BEST_PRAC_MESS]
  * [Log exceptions where you raise them][BEST_PRAC_LWYR]
* [Getting started][GET_STARTED_MAIN]
  * [Project specific customizing][GET_STARTED_CUST]
  * [Create a logger][GET_STARTED_CREA]
  * [Get existing logger][GET_STARTED_GLGR]
  * [Claim ownership][GET_STARTED_CLAI]
  * [Add messages][GET_STARTED_ADDM]
  * [Save the log][GET_STARTED_SAVE]
  * [Destroy the log][GET_STARTED_FREE]
* [Troubleshooting][TRBL_SHTG_MAIN]
  * [Log cannot be found][TRBL_SHTG_NFND]
  * [Enter Debug Mode][TRBL_SHTG_DEBU]
* [Enhancements][ENHO_MAIN]
  * [Data Containers][ENHO_DCON]
  * [Exception Mappers][ENHO_CXMP]
</details>

<details><summary>[[Technical Documentation|Technical-Documentation]]</summary>

* [Naming conventions][NAMING]
</details>