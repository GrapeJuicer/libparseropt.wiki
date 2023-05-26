|Return Value|Found option's `has_arg` param|optarg|optind|About|
|:--|:--|:--|:--|:--|
|0 ~|`NO_ARGUMENT`|`NULL`|Next search index|Found `NO_ARGUMENT` option.|
|0 ~|`REQUIRE_ARGUMENT`|Option's argument|Next search index|Found `REQUIRE_ARGUMENT` option.|
|0 ~|`OPTIONAL_ARGUMENT`|`NULL`<br>Option's argument|Next search index|Found `OPTIONAL_ARGUMENT` option.|
|`PSR_NOT_FOUND`|-|`NULL`|Non-option argument start index|Parse is finished.|
|`PSR_UNKNOWN_OPTION`|-|`NULL`|Found unknown option index|Unknown option is found.|
|`PSR_NO_ARG_HAS_ARG`|`NO_ARGUMENT`|`NULL`|Found invalid option index|`NO_ARGUMENT` option has an argument.|
|`PSR_REQ_ARG_HAS_NO_ARG`|`REQUIRE_ARGUMENT`|`NULL`|Found invalid option index|`REQUIRE_ARGUMENT` has no argument.|
|`PSR_ERROR_HAS_ARG`|-|`NULL`|Found invalid option index|Found option has invalid `has_arg` value.|
|`PSR_ERROR`|-|_Not Defined_|_Not Defined_|Process Error.|
