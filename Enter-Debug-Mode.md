<!-- Links used on this page (Declaration) -->
[CONCEPT_ROOT]:   https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Central-Concepts
[CONCEPT_EXCEPT]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Exceptions
[CONCEPT_ASSERT]: https://github.com/SchwarzIT/sap-usi-logging-api/wiki/Assertions

<!-- Images used on this page (Declaration) -->
[SAAB_MAIN]: https://github.com/SchwarzIT/sap-usi-logging-api/blob/media/SAAB_Main_Screen.png "Transaction SAAB - Main Screen"
[SAAB_BEHA]: https://github.com/SchwarzIT/sap-usi-logging-api/blob/media/SAAB_Assertion_Behavior.png "Transaction SAAB - Assertion Behavior"
[SAAB_PERI]: https://github.com/SchwarzIT/sap-usi-logging-api/blob/media/SAAB_Activation_Period.png "Transaction SAAB - Activation Period"






The logging API will not throw exceptions (see: [Central Concepts][CONCEPT_ROOT] -> [Exceptions][CONCEPT_EXCEPT]). Instead it offers assertions that can be used to analyze problems (see: [Central Concepts][CONCEPT_ROOT] -> [Assertions][CONCEPT_ASSERT]). Since they are inactive by default, they will do nothing when violated. Instead the code behind a assertion will be executed like the assertion did not exist.

You can change this behaviour in transaction **SAAP** as you like. If you proceed as described, the change will only affect your own user.

![alt text][SAAB_MAIN]

The assertions are assigned to the checkpoint group **/USI/BAL_LOG_WRITER**.

![alt text][SAAB_BEHA]

As the API does not use Breakpoints or logpoints so far - only the block assertions is relevant. Change the setting as you like and save. The behavior 'Break' is recommended to search for issues. It will start the debugger whenever an assertion is violated.

![alt text][SAAB_PERI]

Choose the activation period and confirm.