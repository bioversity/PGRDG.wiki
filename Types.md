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
| **kTYPE_TYPED_LIST** | `:type:typed-list` | This data type defines a *list of elements categorised by type*. The list elements are composed by <em>two key/value pairs</em>. The first pair has the {@link kTAG_TYPE} tag as its key and the value represents the type of the element. The second pair has an unspecified tag as the key and the value represents the element's value qualified by the previous pair. No two elements may share the same type and only one element may omit the type pair |
| **kTYPE_SHAPE** | `:type:shape` | This data type defines a *shape structure*, this type of object represents a geometric shape and it is expressed as a GeoJSON construct.<br /><br />It is an array composed by two key/value pairs:<ul><li>`{@link kTAG_SHAPE_TYPE}`: The element indexed by this string contains the code indicating the type of the shape, these are the supported values:<ul><li>`Point`: A point</li><li><tt>LineString</tt>: A list of non closed points.</li><li>`Polygon`: A polygon, including its rings.</li></ul></li><li>`{@link kTAG_SHAPE_GEOMETRY}`: The element indexed by this string contains the *geometry of the shape*, which has a structure depending on the shape type:<ul><li>`Point`: The point is an array of two floating point numbers, respectively the *longitude* and *latitude*.</li><li>`LineString`: A line string is an array of points expressed as the `Point` geometry.</li><li>`Polygon`: A polygon is a list of rings whose geometry is like the `LineString` geometry, except that the first and last point must match.<br />The first ring represents the outer boundary of the polygon, the other rings are optional and represent holes in the polygon.</ul></li></ul> |

### Standard data types
| Variable name | Value | Description |
| :--- | ---: | :--- | :--- |
| **kTYPE_URL** | `:type:url` | A *link* data type indicates that the referred property is a *string* representing an *URL* which is an internet link or network address |

### Enumerated data types
| Variable name | Value | Description |
| :--- | ---: | :--- | :--- |
| **kTYPE_ENUM** | `:type:enum` | An *enumerated* data type indicates that the referred property may only hold *a term reference*, that is, the *global identifier of a term object*. Enumerated values are by default strings and must reference a term object |
| **kTYPE_SET** | `:type:enum-set` | An *enumerated set* data type indicates that the referred property may only hold *a list of term reference*, that is, an array of *term native identifiers*. All the elements of this list must be unique |

| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |
| **** | `:` |  |