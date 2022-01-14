<!-- Links used on this page (Declaration) -->
[FUNC_DOCU_ROOT]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Functional-Documentation
[TRBL_SHTG_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Troubleshooting
[TRBL_SHTG_DEBU]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Enter-Debug-Mode


Whenever unexpected things happen, there will be an assertion in the code. All assertions are assigned to the checkpoint group **/USI/BAL_LOG_WRITER**, so that the behavior of the assertions can controlled via transaction **SAAB**.

If anything does not work as expected, create a user-specific activation in transaction SAAB to log/debug the issues. The process is described unter: [Functional Documentation][FUNC_DOCU_ROOT] -> [Troubleshooting][TRBL_SHTG_MAIN] -> [Enter Debug Mode][TRBL_SHTG_DEBU]