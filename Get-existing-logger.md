<!-- Links used on this page (Declaration) -->
[CONCEPT_ROOT]:   https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts
[CONCEPT_ONELOG]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/One-Log
[TRBL_SHTG_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Troubleshooting
[TRBL_SHTG_NFND]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Log-cannot-be-found

The factory implements a singleton pattern (see: [Central Concepts][CONCEPT_ROOT] -> [One Log][CONCEPT_ONELOG]) and will continue to return the very same logger, until the owner of that logger is done with it and explicitly destroys it. This allows us to get an already existing logger anywhere down the call chain without having to pass it from method to method.

```ABAP
DATA(logger) = /usi/cl_bal_factory=>get_instance( )->get_existing_logger( ).
```

# Regular behavior
The method returns the already bound singleton.

# Error handling
If - for some reason - the logger has not yet been initialized, the method will internally create a new logger and bind the singleton. It will use the default log object (see: [Troubleshooting][TRBL_SHTG_MAIN] -> [Log cannot be found][TRBL_SHTG_NFND]) to do so.