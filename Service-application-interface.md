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