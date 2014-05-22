These pages contains the definitions for the service application interface.<br />
To convert service's file to javascript frontend use the following grep pattern:
```
search: ^define\( "(.+)",.+(\'.+\').*;
replace: var \1 = \2;
```

To convert the definitions into constants:
```
search: ^\tdefine\( \"(.+)\"\,(.+)(\'.+\') \);\r
replace: \tconst \1 =   \2\3;\r
```