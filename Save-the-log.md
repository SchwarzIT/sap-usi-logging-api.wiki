<!-- Links used on this page (Declaration) -->
[CONCEPT_OWNRSP]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Loggers-have-owners

The add_*-methods of the log writer will add messages to the buffer.   
Calling the save-method will actually write them to the database.

```ABAP
logger->save( token ).
```

As it should be the decision of the [log owner][CONCEPT_OWNRSP], if and how often the log will be saved, the token is needed to execute that method.