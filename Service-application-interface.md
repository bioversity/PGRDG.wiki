This page is a formatted version of comments in `Api.inc.php` file.

---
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

### REQUEST

| Variable name | Value | Type | Description |
| :--- | :---: | :--- | :--- |
| **kAPI_REQUEST_OPERATION** | `op` | Operation | *This tag identifies the service operation* |
