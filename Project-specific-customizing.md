<!-- Links used on this page (Declaration) -->
[CUST_LGLV_PROD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Product-specific-Log-Level
[CUST_LGLV_RTIM]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Retention-Time
[CUST_LGLV_DCON]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing%3A-Relevant-Data-Containers
[BEST_PRAC_USEC]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Log-based-on-use-cases
[BEST_PRAC_OTBD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices:-Only-log-temporary-errors-by-default

# Define Log Objects
Before integrating the API into a new project you need to define a log object and subobjects in transaction **SLG0**.

Please refer to the [best practices][BEST_PRAC_USEC] in order to get that right.

# Customize your project
The bare minimum that needs to be customized for every application is the [product specific log level][CUST_LGLV_PROD].
It is recommended to [log only temporary errors by default][BEST_PRAC_OTBD].

You might also want to check, if the default [retention times][CUST_LGLV_RTIM] are feasible for your development.

The [log-level-specific data-container-customizing][CUST_LGLV_DCON] is normally kept 'as is', but feel free to check that anyway.