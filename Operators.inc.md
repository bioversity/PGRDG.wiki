This page contains the enumerated set definition of all standard match operators.

###String operators

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kOPERATOR_EQUAL** | `$EQ` | Equal | *This enumeration represents equality* |
| **kOPERATOR_EQUAL_NOT** | `$NE` | Not equal | *This enumeration represents inequality* |
| **kOPERATOR_PREFIX** | `$PX` | Prefix | *This enumeration represents prefix comparaison: <i>starts with</i> (for strings)* |
| **kOPERATOR_CONTAINS** | `$CX` | Contains | *This enumeration represents content comparaison: <i>contains</i> (for strings) |
| **kOPERATOR_SUFFIX** | `$SX` | Suffix | This enumeration represents suffix comparaison: <i>ends with</i> (for strings) |
| **kOPERATOR_REGEX** | `$RE` | Regular expression | *This enumeration represents a regular expression (for strings)* |


===
###Range operators

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kOPERATOR_IRANGE** | `$IRG` | Range inclusive | *This enumeration represents a range including limits* |
| **kOPERATOR_ERANGE** | `$ERG` | Range exclusive | *This enumeration represents a range excluding limits* |


===
###Modifiers

| Variable name | Value | Type | Description |
| :--- | ---: | :--- | :--- |
| **kOPERATOR_NOCASE** | `$i` | Case insensitive | *This enumeration indicates a case and accent insensitive match* |