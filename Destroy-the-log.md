<!-- Links used on this page (Declaration) -->
[CONCEPT_ROOT]:   https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts
[CONCEPT_ONELOG]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/One-Log
[CONCEPT_OWNRSP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Loggers-have-owners


The rule of thumb is: If you open a log, you must destroy it, once you are done with it.

This is especially important, if you are logging in e.g. BAdIs, that are called by multiple applications. If the BAdI is called, before the main application gets the chance to open a log and does not destroy the logger, once it is done, the singleton (see: [Central Concepts][CONCEPT_ROOT]-> [One Log][CONCEPT_ONELOG]) will remain bound, which forces that other application under the BAdIs log. Additionally, the other application would not be able to save the log, as it is not the owner (see: [Central Concepts][CONCEPT_ROOT]-> [Loggers have owners][CONCEPT_OWNRSP]) of the log!

**Failing to destroy a logger once you don't need it anymore might break other peoples logs!**

```ABAP
logger->free( token ).
```