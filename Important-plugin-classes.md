<!-- Links used on this page (Declaration) -->
[DATA_CONTAINERS]:   ./Data-Containers
[TEXT_CONTAINERS]:   ./Text-Containers
[EXCEPTION_MAPPERS]: ./Add-Exception-Mapper


The logging API is extensible via plugins.

| Plugin Type                            | Description |
| -------------------------------------- | --- |
| [Data Containers][DATA_CONTAINERS]     | Used to attach additional data (e.g. Callstack, internal tables) to log messages. |
| [Text Containers][TEXT_CONTAINERS]     | Used to store title texts of data containers.<br />Needed to tell multiple instances of multi-use-containers apart. |
| [Exception mappers][EXCEPTION_MAPPERS] | Used internally to create data container collections from exceptions.<br />The default implementation should be sufficient in most cases. |