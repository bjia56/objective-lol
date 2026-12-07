# JSON Module

## Import

```lol
BTW Full import
I CAN HAS JSON?

BTW Selective import examples
I CAN HAS FROM_JSON FROM JSON?
I CAN HAS TO_JSON FROM JSON?
```

## Json Serialization

### TO_JSON

Serializes any Objective-LOL value to a JSON string.
NOTHIN becomes null, BOOL becomes true/false, INTEGR and DUBBLE become numbers,
STRIN becomes a JSON string, BUKKIT becomes a JSON array, and BASKIT becomes
a JSON object. Other object types and circular references are not supported and will raise an exception.

**Returns:** STRIN

**Parameters:**
- `VALUE` (): The value to serialize

**Example: Serialize a map containing an array**

```lol
I HAS A VARIABLE ITEMS TEH BUKKIT ITZ NEW BUKKIT
ITEMS DO PUSH WIT 1
ITEMS DO PUSH WIT "two"
I HAS A VARIABLE OBJ TEH BASKIT ITZ NEW BASKIT
OBJ DO PUT WIT "items" AN WIT ITEMS
I HAS A VARIABLE TEXT TEH STRIN ITZ TO_JSON WIT OBJ
BTW TEXT is {"items":[1,"two"]}
```

**Note:** Raises an exception for unsupported object types such as user-defined class instances

## Json Deserialization

### FROM_JSON

Parses a JSON string and returns the corresponding Objective-LOL value.
JSON null becomes NOTHIN, booleans become BOOL, numbers become DUBBLE,
strings become STRIN, arrays become BUKKIT, and objects become BASKIT.

**Returns:** 

**Parameters:**
- `STR` (): The JSON string to parse

**Example: Parse a JSON object**

```lol
I HAS A VARIABLE OBJ TEH BASKIT ITZ FROM_JSON WIT "{\"name\":\"Bob\"}"
SAYZ WIT (OBJ DO GET WIT "name")
```

**Note:** All JSON numbers become DUBBLE, so 42 is parsed as 42.0

**Note:** Raises an exception if the input is not valid JSON

