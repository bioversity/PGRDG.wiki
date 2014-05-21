### Primitive data types
| Variable name | Value | Description |
| :--- | ---: | :--- | :--- |
| **kTYPE_MIXED** | `:type:mixed` | A *mixed* data type indicates that the referred property may take any data type |
| **kTYPE_STRING** | `:type:string` | A *string* data type indicates that the referred property may hold *UNICODE* characters, this type *does not include binary data* |
| **kTYPE_INT** | `:type:int` | An *integer* data type indicates that the referred property may hold a *32 or 64 bit integral numeric value* |
| **kTYPE_FLOAT** | `:type:float` | A *float* data type indicates that the referred property may hold a *floating point number*, also known as *double* or *real*. The precision of such value is not inferred, in general it will be a *32 or 64 bit real* |

### Structured data types
| Variable name | Value | Description |
| :--- | ---: | :--- | :--- |
| **kTYPE_STRUCT** | `:type:struct` | This data type defines a <em>structure</em>, this means that the value will be an *object* or an array of objects if the data kind is a list |
| **kTYPE_ARRAY** | `:type:array` | This data type defines a *list of key/value pairs*, the key will be in general a string, while the value type is not inferred. This data type usually applies to arrays in which the key part is the discriminant and determines the type of the value, while traditional arrays are better defined by a fixed data type and a list data kind |
| **kTYPE_LANGUAGE_STRINGS** | `:type:language-strings` | This data type defines a *list of strings expressed in different languages*. The list elements are composed by *two key/value pairs*. The first pair has the {@link kTAG_LANGUAGE} tag as its key and the value represents the language code. The second pair has the {@link kTAG_TEXT} as its key and the value represents the text expressed in the language defined by the first pair. No two elements may share the same language and only one element may omit the language pair |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |