<!-- Links used on this page (Declaration) -->
[CUST_ROOT]:      https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Customizing
[CUST_LGLV_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Log-Levels
[CUST_LGLV_PROD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Product-specific-Log-Level
[CUST_LGLV_DCON]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Relevant-Data-Containers
[CUST_LGLV_RTIM]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Retention-Time

[BEST_PRAC_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Best-Practices
[BEST_PRAC_USEC]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Log-based-on-use-cases
[BEST_PRAC_OTBD]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Only-log-temporary-errors-by-default




# Define Log Objects
Before integrating the API into a new project you need to define a log object and subobjects in transaction **SLG0**.

Please refer to the best practices in order to get that right (see: [Best Practices][BEST_PRAC_MAIN] -> [Log based on use cases][BEST_PRAC_USEC]).

# Customize your project
The bare minimum that needs to be customized for every application is the product specific log level (see: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Product specific Log Level][CUST_LGLV_PROD]).

It is recommended to log only temporary errors by default (see: [Best Practices][BEST_PRAC_MAIN] -> [Only log temporary errors by default][BEST_PRAC_OTBD]).

You might also want to check, if the default retention times are feasible for your development (see: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Retention Time][CUST_LGLV_RTIM]).

The log-level specific data-container-customizing is normally kept 'as is', but feel free to check that anyway (see: [Customizing][CUST_ROOT] -> [Log Levels][CUST_LGLV_MAIN] -> [Relevant Data Containers][CUST_LGLV_DCON]).