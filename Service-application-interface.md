**Note: this page is a formatted version of comments in [Api.inc.php](https://github.com/milko/OntologyWrapper/blob/dfef12b370949b16ee96dadc2b7f5170b7745956/Library/definitions/Api.inc.php) file.**

This file contains the definitions for the service application interface.<br />
To convert this file to javascript use the following grep pattern:
```
search: ^define\( "(.+)",.+(\'.+\').*;
replace: var \1 = \2;
```

To convert the definitions into constants:
```
search: ^\tdefine\( \"(.+)\"\,(.+)(\'.+\') \);\r
replace: \tconst \1 =   \2\3;\r
```

---
### Request

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kAPI_REQUEST_OPERATION** | `op` | Operation | *This tag identifies the service operation* |
| **kAPI_REQUEST_LANGUAGE** | `lang` | Language | *This tag identifies the service default language* |
| **kAPI_REQUEST_PARAMETERS** | `param` | Parameters | *This tag identifies the service parameters* |

===
### Response

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kAPI_RESPONSE_STATUS** | `status` | Status | *This tag identifies the status section which provides information on the outcome of the operation, which includes the eventual error message if the operation failed* |
| **kAPI_RESPONSE_PAGING** | `paging` | Paging | *This tag identifies the paging section which provides information on the number of affected records, skipped records, the maximum number of returned records and the actual number of returned records* |
| **kAPI_RESPONSE_RESULTS** | `results` | Results | *This tag identifies the results section which holds the operation result* |
| **kAPI_RESULTS_DICTIONARY** | `dictionary` | Dictionary | *This tag indicates the results dictionary* |

===
### Status

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kAPI_STATUS_STATE** | `state` | State | *This tag provides a general indicatrion on the outcome of the operation, it can take two values:*<ul><li>*[kAPI_STATE_IDLE](#State): This indicates that the operation has not yet started*</li><li>*[kAPI_STATE_OK](#State): This indicates that the operation was successful*</li><li>*[kAPI_STATE_ERROR](#State): This indicates that the operation failed*</li></ul> |

===
